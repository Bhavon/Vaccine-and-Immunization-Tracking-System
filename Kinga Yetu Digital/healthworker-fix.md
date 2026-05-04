# Health Worker Dashboard Fix Guide

This document contains step-by-step instructions to fix all identified issues in the Health Worker Dashboard.

---

## Issues Overview

| # | Issue | Severity | File | Line |
|---|-------|----------|-----|------|
| 1 | Wrong data access for upcoming appointments | Critical | HealthWorkerDashboard.tsx | 1027-1039 |
| 2 | Missing CHECKED_IN status mapping | Critical | HealthWorkerDashboard.tsx | 1019-1022 |
| 3 | Queue summary uses wrong status values | Medium | HealthWorkerDashboard.tsx | 1089-1097 |
| 4 | No error boundaries for API failures | High | HealthWorkerDashboard.tsx | Multiple |
| 5 | Hardcoded subtitle values | Low | HealthWorkerDashboard.tsx | 431-437 |
| 6 | Debug console.log statements | Low | HealthWorkerDashboard.tsx | Multiple |
| 7 | Search doesn't filter upcoming appointments | Medium | HealthWorkerDashboard.tsx | 624 |
| 8 | No pagination - only 10 children shown | Low | HealthWorkerDashboard.tsx | 984-987 |
| 9 | Facility setup state not persisted | Medium | HealthWorkerDashboard.tsx | 1121 |
| 10 | Missing null checks on nested properties | Medium | HealthWorkerDashboard.tsx | 991-993 |

---

## Step-by-Step Fixes

### Fix #1: Wrong Data Access for Upcoming Appointments (CRITICAL)

**Current Code (Line 1027-1039):**
```javascript
const upcomingAppointments: Appointment[] = React.useMemo(() => {
  if (!upcomingData?.vaccines) return [];
  return upcomingData.vaccines.map((schedule: any) => ({
    id: schedule.scheduleId,
    childName: schedule.childName || 'Unknown',
    age: schedule.childDateOfBirth ? 
      `${Math.floor((new Date().getTime() - new Date(schedule.childDateOfBirth).getTime()) / (1000 * 60 * 60 * 24 * 30))} months` : 'Unknown',
    vaccine: schedule.vaccineName || 'N/A',
    time: new Date(schedule.dueDate).toLocaleDateString('en-KE', { weekday: 'short', month: 'short', day: 'numeric' }),
    status: 'scheduled' as AppointmentStatus,
    parentName: schedule.parentName,
  }));
}, [upcomingData]);
```

**Fix:**
```javascript
const upcomingAppointments: Appointment[] = React.useMemo(() => {
  if (!upcomingData?.data) return [];
  return upcomingData.data.map((schedule: any) => ({
    id: schedule.id,
    childName: schedule.child?.firstName 
      ? `${schedule.child.firstName} ${schedule.child.lastName || ''}` 
      : 'Unknown',
    age: schedule.child?.dateOfBirth ? 
      `${Math.floor((new Date().getTime() - new Date(schedule.child.dateOfBirth).getTime()) / (1000 * 60 * 60 * 24 * 30))} months` : 'Unknown',
    vaccine: schedule.vaccine?.name || schedule.vaccineName || 'N/A',
    time: new Date(schedule.scheduledDate || schedule.dueDate).toLocaleDateString('en-KE', { weekday: 'short', month: 'short', day: 'numeric' }),
    status: 'scheduled' as AppointmentStatus,
    parentName: schedule.child?.parent?.firstName 
      ? `${schedule.child.parent.firstName} ${schedule.child.parent.lastName || ''}` 
      : undefined,
  }));
}, [upcomingData]);
```

**Explanation:** The API returns `{ data: [...] }` not `{ vaccines: [...] }`.

---

### Fix #2: Missing CHECKED_IN Status Mapping (CRITICAL)

**Current Code (Line 1019-1022):**
```javascript
status: (schedule.status === 'COMPLETED' ? 'completed' : 
        schedule.status === 'CANCELLED' ? 'no-show' :
        schedule.status === 'IN_PROGRESS' ? 'waiting' : 'scheduled') as AppointmentStatus
```

**Fix:**
```javascript
status: (schedule.status === 'COMPLETED' || schedule.status === 'COMPLETED' ? 'completed' : 
        schedule.status === 'CANCELLED' || schedule.status === 'NO_SHOW' ? 'no-show' :
        schedule.status === 'CHECKED_IN' ? 'checked-in' :
        schedule.status === 'IN_PROGRESS' ? 'waiting' : 'scheduled') as AppointmentStatus
```

**Explanation:** Added `CHECKED_IN` status mapping and also handle `NO_SHOW` as `no-show`.

---

### Fix #3: Queue Summary Wrong Status Values (MEDIUM)

**Current Code (Line 1089-1097):**
```javascript
const queueSummary: QueueSummary = React.useMemo(() => {
  const scheduleItems = (schedulesData?.data || []) as any[];
  return {
    checkedIn: scheduleItems.filter((s) => s.status === 'CHECKED_IN').length,
    waiting: scheduleItems.filter((s) => s.status === 'IN_PROGRESS').length,
    completed: scheduleItems.filter((s) => s.status === 'COMPLETED').length,
    noShows: scheduleItems.filter((s) => s.status === 'NO_SHOW' || s.status === 'CANCELLED').length,
  };
}, [schedulesData]);
```

**Fix:**
```javascript
const queueSummary: QueueSummary = React.useMemo(() => {
  const scheduleItems = (schedulesData?.data || []) as any[];
  return {
    checkedIn: scheduleItems.filter((s) => s.status === 'CHECKED_IN').length,
    waiting: scheduleItems.filter((s) => 
      s.status === 'IN_PROGRESS' || s.status === 'WAITING'
    ).length,
    completed: scheduleItems.filter((s) => s.status === 'COMPLETED').length,
    noShows: scheduleItems.filter((s) => 
      s.status === 'NO_SHOW' || s.status === 'CANCELLED'
    ).length,
  };
}, [schedulesData]);
```

---

### Fix #4: Add Error Boundaries (HIGH)

**Add this component at the top of the file:**
```javascript
const DashboardErrorBoundary: React.FC<{ children: React.ReactNode }> = ({ children }) => {
  const [hasError, setHasError] = useState(false);
  const [error, setError] = useState<Error | null>(null);

  React.useEffect(() => {
    const errorHandler = (event: ErrorEvent) => {
      setHasError(true);
      setError(event.error);
    };
    window.addEventListener('error', errorHandler);
    return () => window.removeEventListener('error', errorHandler);
  }, []);

  if (hasError) {
    return (
      <div className="flex flex-col items-center justify-center min-h-screen p-6">
        <AlertCircle className="h-12 w-12 text-rose-500 mb-4" />
        <h2 className="text-xl font-semibold text-gray-900 dark:text-white mb-2">
          Something went wrong
        </h2>
        <p className="text-gray-600 dark:text-gray-400 mb-4">
          {error?.message || 'An unexpected error occurred'}
        </p>
        <button
          onClick={() => window.location.reload()}
          className="px-4 py-2 bg-primary-600 text-white rounded-lg hover:bg-primary-700"
        >
          Reload Page
        </button>
      </div>
    );
  }

  return <>{children}</>;
};
```

**Wrap the main content:**
```javascript
<DashboardErrorBoundary>
  <main className="...">
    {/* existing code */}
  </main>
</DashboardErrorBoundary>
```

---

### Fix #5: Remove Hardcoded Subtitle Values (LOW)

**Current Code (Line 431-437):**
```javascript
{
  id: 'appointments',
  label: "Today's Appointments",
  value: appointments.length,
  subtitle: '3 remaining',  // Hardcoded!
  icon: CalendarCheck,
  color: 'primary',
  trend: null,
},
```

**Fix:**
```javascript
const remainingCount = appointments.filter(a => 
  a.status === 'scheduled' || a.status === 'checked-in'
).length;

{
  id: 'appointments',
  label: "Today's Appointments",
  value: appointments.length,
  subtitle: `${remainingCount} remaining`,
  icon: CalendarCheck,
  color: 'primary',
  trend: null,
},
```

Do the same for other stats.

---

### Fix #6: Remove Debug Console.log Statements (LOW)

Find and remove these lines:

- Line ~1155: `console.log('[HealthWorkerDashboard] refetchUser result:', response);`
- Line ~1171: `console.log('View child profile:', childId);`
- Line ~1250: `console.log('Stat clicked:', stat);`

Simply delete these lines.

---

### Fix #7: Search Filters Upcoming Appointments (MEDIUM)

**Current Code (Line 622-624):**
```javascript
{(activeTab === 'today' ? filteredAppointments : upcoming).map((appt) => {
  // Both filteredAppointments and upcoming are used, but only filteredAppointments is filtered
```

**Fix - Update the component interface:**
```javascript
const AppointmentsSection: React.FC<{
  appointments: Appointment[];
  upcoming: Appointment[];
  searchTerm: string;
  onSearchChange: (value: string) => void;
  onRecordClick: (appointmentId: string) => void;
}> = ({ appointments, upcoming, searchTerm, onSearchChange, onRecordClick }) => {
  const [activeTab, setActiveTab] = useState<'today' | 'upcoming'>('today');
  
  const filteredAppointments = appointments.filter(
    (a) =>
      a.childName.toLowerCase().includes(searchTerm.toLowerCase()) ||
      a.vaccine.toLowerCase().includes(searchTerm.toLowerCase())
  );

  // Add filtering for upcoming too
  const filteredUpcoming = upcoming.filter(
    (a) =>
      a.childName.toLowerCase().includes(searchTerm.toLowerCase()) ||
      a.vaccine.toLowerCase().includes(searchTerm.toLowerCase())
  );
  
  return (
    // ... in the render section change:
    {(activeTab === 'today' ? filteredAppointments : filteredUpcoming).map((appt) => {
```

---

### Fix #8: Add Pagination Link for Children (LOW)

**Current Code (Line 703-708):**
```javascript
<button
  onClick={onViewAll}
  className="flex items-center gap-1 text-sm text-primary-600 hover:text-primary-700 dark:text-primary-400 font-medium"
>
  View All <ChevronRight className="h-4 w-4" />
</button>
```

**Fix - Add "View All" with page count:**
```javascript
const totalChildren = childrenData?.total || dashboardChildren.length;

<button
  onClick={onViewAll}
  className="flex items-center gap-1 text-sm text-primary-600 hover:text-primary-700 dark:text-primary-400 font-medium"
>
  View All ({totalChildren}) <ChevronRight className="h-4 w-4" />
</button>
```

---

### Fix #9: Persist Facility Setup State (MEDIUM)

**Current Code (Line 1121):**
```javascript
const [facilitySetupCompleted, setFacilitySetupCompleted] = useState(false);
```

**Fix:**
```javascript
// Use localStorage to persist facility setup status
const [facilitySetupCompleted, setFacilitySetupCompleted] = useState<boolean>(() => {
  if (typeof window !== 'undefined') {
    return localStorage.getItem('facilitySetupCompleted') === 'true';
  }
  return false;
});

// Update when facility is set up
const handleFacilitySuccess = async (facility?: any) => {
  // ... existing code ...
  
  localStorage.setItem('facilitySetupCompleted', 'true');
  setFacilitySetupCompleted(true);
  setShowFacilityModal(false);
  navigate(HEALTH_WORKER_BASE_PATH, { replace: true });
};
```

---

### Fix #10: Improve Null Checks for Nested Properties (MEDIUM)

**Current Code (Line 991-993):**
```javascript
const { data: inventoryData, isLoading: inventoryLoading } = useGetInventoryQuery(
  { facilityId: user?.healthWorker?.facility?.id },
  { skip: !user?.healthWorker?.facility?.id }
);
```

**Fix:**
```javascript
const facilityId = user?.healthWorker?.facility?.id;

const { data: inventoryData, isLoading: inventoryLoading } = useGetInventoryQuery(
  { facilityId },
  { skip: !facilityId }
);
```

**Also improve the age calculation function:**
```javascript
const calculateAge = (dateOfBirth: string | undefined): string => {
  if (!dateOfBirth) return 'Unknown';
  const months = Math.floor(
    (new Date().getTime() - new Date(dateOfBirth).getTime()) / (1000 * 60 * 60 * 24 * 30)
  );
  if (months < 1) return 'Newborn';
  if (months < 12) return `${months} months`;
  const years = Math.floor(months / 12);
  const remainingMonths = months % 12;
  if (remainingMonths === 0) return `${years} year${years > 1 ? 's' : ''}`;
  return `${years}y ${remainingMonths}m`;
};
```

---

## Summary Checklist

After applying all fixes, verify:

- [ ] Upcoming appointments tab shows data (not empty)
- [ ] CHECKED_IN status displays correctly
- [ ] Queue summary shows accurate counts
- [ ] API errors display friendly message
- [ ] Stats subtitles are calculated dynamically
- [ ] No console.log debug statements remain
- [ ] Search works on both Today and Upcoming tabs
- [ ] "View All" shows total child count
- [ ] Facility setup persists across refreshes
- [ ] No console errors about undefined properties

---

## Testing Steps

1. Restart the development server: `npm run dev`
2. Log in as a health worker
3. Check the Upcoming tab - should show appointments
4. Check the queue summary - counts should match actual data
5. Test the search on both tabs
6. Try searching while on Upcoming tab
7. Check browser console for errors
8. Refresh the page - facility modal should not appear again after setup