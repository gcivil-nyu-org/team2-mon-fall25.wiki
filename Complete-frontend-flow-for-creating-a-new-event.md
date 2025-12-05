### 1. Frontend Interaction (React Components)

**Entry Point**: User clicks "Add to Calendar" -> "Smart Schedule" in the calendar interface.

1.  **Trigger Modal**:
    *   The button in [`AddToCalendar.tsx`](https://github.com/gcivil-nyu-org/team2-mon-fall25/blob/develop/frontend/src/components/calendar/AddToCalendar.tsx) triggers the [`onSmartSchedule()`](https://github.com/gcivil-nyu-org/team2-mon-fall25/blob/5e8c85db9bfd0877bf86b3aeb010bf1477b4b231/frontend/src/components/calendar/AddToCalendar.tsx#L24) callback. (`onSmartSchedule()` sets `ShowSmart` to be true [`onSmartSchedule={() => setShowSmart(true)}`](https://github.com/gcivil-nyu-org/team2-mon-fall25/blob/5e8c85db9bfd0877bf86b3aeb010bf1477b4b231/frontend/src/App.tsx#L561)
    *   This opens the [`SmartScheduleModal.tsx`](https://github.com/gcivil-nyu-org/team2-mon-fall25/blob/develop/frontend/src/components/modals/SmartScheduleModal.tsx) component.

2.  **Get Recommended Times**:
    *   User enters title, duration, date, and selects attendees([Front components](https://github.com/gcivil-nyu-org/team2-mon-fall25/blob/5e8c85db9bfd0877bf86b3aeb010bf1477b4b231/frontend/src/components/modals/SmartScheduleModal.tsx#L270), people who are `selected` will be added into attendees list) into the Smart Schedule panel opened in the Step 1.
    *   Clicking "Find Best Times" triggers [`findBestTimes()`](https://github.com/gcivil-nyu-org/team2-mon-fall25/blob/5e8c85db9bfd0877bf86b3aeb010bf1477b4b231/frontend/src/components/modals/SmartScheduleModal.tsx#L113).
    *   Calls the [`getRecommendedSlots`](https://github.com/gcivil-nyu-org/team2-mon-fall25/blob/5e8c85db9bfd0877bf86b3aeb010bf1477b4b231/frontend/src/components/modals/SmartScheduleModal.tsx#L122) API to retrieve available time slots.

3.  **User Confirms Booking**:
    *   User clicks on one of the recommended time slots (Slot).
    *   Triggers the [`schedule(slot)`](https://github.com/gcivil-nyu-org/team2-mon-fall25/blob/5e8c85db9bfd0877bf86b3aeb010bf1477b4b231/frontend/src/components/modals/SmartScheduleModal.tsx#L177) function.
    *   Post request's body: 
```Json
{
    "title": "test",
    "description": "Meeting with Xingyu Li",
    "start_time": "2025-12-13T16:00:00.000Z",
    "end_time": "2025-12-13T16:30:00.000Z",
    "event_type": "INDIVIDUAL",
    "location": "none",
    "attendees": [
        "f7dbd691-9bdf-4177-8048-880ba137759d"
    ]
}
```
_**Note: The users in attendees are identified by their uuid field, not by the primary key of the user table in Supabase.**_

In short, from [`attendees: selected`](https://github.com/gcivil-nyu-org/team2-mon-fall25/blob/5e8c85db9bfd0877bf86b3aeb010bf1477b4b231/frontend/src/components/modals/SmartScheduleModal.tsx#L199) you can obtain the information of all users who need to be notified for this event (the creator is not included in selected).

### 2. Frontend Initiates Request (API Client)

In the `schedule` function of [`SmartScheduleModal.tsx`](https://github.com/gcivil-nyu-org/team2-mon-fall25/blob/develop/frontend/src/components/modals/SmartScheduleModal.tsx):

```typescript
// 1. Build Payload
const response = await createEvent({
  title: title.trim(),
  description: `Meeting with...`,
  start_time: slot.start.toISOString(), // ISO format time
  end_time: slot.end.toISOString(),
  event_type: "INDIVIDUAL",
  attendees: selected, // List of attendee IDs
});
```

Calls [`createEvent`](https://github.com/gcivil-nyu-org/team2-mon-fall25/blob/5e8c85db9bfd0877bf86b3aeb010bf1477b4b231/frontend/src/lib/api.ts#L152) in `src/lib/api.ts`:

```typescript
export async function createEvent(payload: CreateEventPayload): Promise<BackendEvent> {
  // 2. Call authenticatedFetch
  const response = await authenticatedFetch(`${API_BASE_URL}/api/events/`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(payload),
  });
  // ...
}
```