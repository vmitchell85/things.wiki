# Task

The `Task` model corresponds to a Task in Things.

## Relationships

```php

$task = Task::first(); // Returns instance of Vmitchell85\Things\Task::class

// Project
$project = $task->rProject; // Returns instance of Vmitchell85\Things\Project::class

// Area
$area = $task->rArea; // Returns instance of Vmitchell85\Things\Area::class

// Checklist Items
$items = $task->rChecklistItems; // Returns collection of Vmitchell85\Things\ChecklistItem::class

// Tags
$tags = $task->rTags; // Returns collection of Vmitchell85\Things\Tag::class

```

## Columns

### Most Commonly Used

* uuid (TEXT)
* title (TEXT)
* notes (TEXT)
* status (INTEGER)
* area (TEXT)
* project (TEXT)
* todayIndex (INTEGER)

### Remaining

* userModificationDate (REAL)
* creationDate (REAL)
* trashed (INTEGER)
* type (INTEGER)
* dueDate (REAL)
* dueDateOffset (INTEGER)
* stopDate (REAL)
* start (INTEGER)
* startDate (REAL)
* index (INTEGER)
* repeatingTemplate (TEXT)
* delegate (TEXT)
* recurrenceRule (BLOB)
* instanceCreationStartDate (REAL)
* instanceCreationPaused (INTEGER)
* instanceCreationCount (INTEGER)
* afterCompletionReferenceDate (REAL)
* actionGroup (TEXT)
* untrashedLeafActionsCount (INTEGER)
* openUntrashedLeafActionsCount (INTEGER)
* checklistItemsCount (INTEGER)
* openChecklistItemsCount (INTEGER)
* startBucket (INTEGER)
* alarmTimeOffset (REAL)
* lastAlarmInteractionDate (REAL)
* todayIndexReferenceDate (REAL)
* nextInstanceStartDate (REAL)
* dueDateSuppressionDate (REAL)
* leavesTombstone (INTEGER)
* repeater (BLOB)
* repeaterMigrationDate (REAL)
* repeaterRegularSlotDatesCache (BLOB)
* notesSync (INTEGER)