# Logical Error Analysis: Vaccine Administration Facility Not Found

## Problem Summary
When a health worker logs in for the first time, sets up a facility (e.g., "Nairobi Hospital"), and then tries to record a vaccination, the UI displays "Unknown Facility" and vaccination administration fails with error: *"Facility information is required to record this vaccination."*

---

## Root Causes

### **Issue #1: Vaccination Schedules Created WITHOUT FacilityId**
**Location**: [backend/src/schedules/schedule-calculator.service.ts](backend/src/schedules/schedule-calculator.service.ts#L128-L135)

**Problem**: When vaccination schedules are generated during child registration, they are created WITHOUT a `facilityId`:

```typescript
await this.prisma.vaccinationSchedule.create({
  data: {
    childId,
    parentId: child.parentId,
    vaccineId: vaccine.id,
    dueDate,
    status: 'SCHEDULED',
    // ❌ NO facilityId SET
  },
});
```

**Why it breaks**:
- Schedules are created when a child is registered (before the health worker sets up a facility)
- When the health worker later tries to record vaccination, the schedule has no way to identify which facility it belongs to
- The frontend code in [frontend/src/pages/vaccinations/RecordVaccination.tsx](frontend/src/pages/vaccinations/RecordVaccination.tsx#L38) tries:
  ```tsx
  const facilityId = schedule?.facilityId || (user as any)?.healthWorker?.facility?.id || '';
  ```
  - First fallback is empty (schedule has no facilityId)
  - Second fallback depends on user context being up-to-date

---

### **Issue #2: Get Schedule Query Doesn't Include Facility Relationship**
**Location**: [backend/src/schedules/schedules.service.ts](backend/src/schedules/schedules.service.ts#L366-L407)

**Problem**: The `findOne()` method doesn't include the `facility` relationship:

```typescript
async findOne(id: string): Promise<ScheduleResponseDto> {
  const schedule = await this.prisma.vaccinationSchedule.findUnique({
    where: { id },
    include: {
      child: { /* ... */ },
      vaccine: { /* ... */ },
      // ❌ facility NOT INCLUDED
    },
  });
  //...
}
```

**Why it breaks**:
- Frontend code tries to display facility name: `schedule?.facility?.name` → **undefined**
- Falls back to displaying `facilityId` string or "Unknown Facility"
- Even though the facility object should be included, it's not queried from the database

---

### **Issue #3: Health Worker Facility Not Properly Linked**
**Location**: [frontend/src/Dashboard/HealthWorkerDashboard/FacilitySetupModal.tsx](frontend/src/Dashboard/HealthWorkerDashboard/FacilitySetupModal.tsx#L60-L65)

**Problem**: After facility creation, the code calls `await refetchUser()` to update the auth context:

```typescript
await createFacility(data).unwrap();
showToast({ type: 'success', message: 'Facility created successfully! Redirecting...' });

// Refetch user to get updated healthWorker.facility
await refetchUser();
```

**Why it might break**:
- The `refetchUser()` call should update the user context with the new facility
- However, if the health worker navigates away or the auth context isn't properly persisted, the facility data might not be available when RecordVaccination page loads
- The fallback in RecordVaccination: `(user as any)?.healthWorker?.facility?.id` may be undefined

---

## Data Flow Breakdown

```
✅ WORKS:
1. Health worker logs in
2. FacilitySetupModal opens
3. Health worker enters facility details
4. Backend creates facility (HealthFacility record)
5. Frontend calls refetchUser()
6. Auth context updated with healthWorker.facility

❌ FAILS:
7. Child was already registered → schedule created WITHOUT facilityId
8. Health worker tries to record vaccination
9. RecordVaccination page loads
   - Tries: schedule?.facilityId → undefined (never set)
   - Tries: user?.healthWorker?.facility?.id → might be undefined if auth not persisted
   - Shows: "Unknown Facility"
   - Validation fails: "Facility information is required"
```

---

## What Needs to Be Fixed

### Fix #1: Include Facility in Schedule Query
**File**: [backend/src/schedules/schedules.service.ts](backend/src/schedules/schedules.service.ts#L366-L407)

Add `facility` to the include object in `findOne()`:
```typescript
include: {
  child: { /* ... */ },
  vaccine: { /* ... */ },
  facility: {  // ✅ ADD THIS
    select: {
      id: true,
      name: true,
      code: true,
      type: true,
    },
  },
}
```

### Fix #2: Set FacilityId When Creating Schedules
**File**: [backend/src/schedules/schedule-calculator.service.ts](backend/src/schedules/schedule-calculator.service.ts#L128-L135)

Need to determine and set `facilityId` when creating schedules:
```typescript
await this.prisma.vaccinationSchedule.create({
  data: {
    childId,
    parentId: child.parentId,
    vaccineId: vaccine.id,
    dueDate,
    status: 'SCHEDULED',
    facilityId: child.birthFacilityId,  // ✅ ADD THIS (link to birth facility)
  },
});
```

### Fix #3: Link Child to Health Worker's Facility
During child registration, if a health worker is registering a child, link the child to the health worker's facility:
- When a health worker creates a child, the child should be associated with the health worker's facility
- This ensures schedules created for that child have a facility context

---

## The Logical Chain of Failure

```
ENTRY POINT: Health Worker Creates Facility (First Time Login)
     ↓
TIMING ISSUE: Child was registered BEFORE facility was created
     ↓
MISSING DATA: Vaccination schedule has NO facilityId (created earlier)
     ↓
QUERY ISSUE: Schedule query doesn't include facility relationship
     ↓
DISPLAY FAILS: UI can't get facility?.name, falls back to facilityId
     ↓
FALLBACK FAILS: user?.healthWorker?.facility might not be in auth context
     ↓
RESULT: Shows "Unknown Facility", validation error on submit
```

---

## Why This Breaks Vaccine Administration

The vaccine administration flow requires THREE pieces of information:
1. **childId** ✅ Available from schedule
2. **vaccineId** ✅ Available from schedule  
3. **facilityId** ❌ NOT available - schedule has no facilityId, user context may not be updated

All three are required in [frontend/src/pages/vaccinations/RecordVaccination.tsx](frontend/src/pages/vaccinations/RecordVaccination.tsx#L68-L80):

```typescript
if (!facilityId) {
  toast.error('Facility information is required to record this vaccination.');
  return;
}
```

And the backend validation in [backend/src/immunizations/immunizations.service.ts](backend/src/immunizations/immunizations.service.ts#L82-L110) confirms facility must exist.
