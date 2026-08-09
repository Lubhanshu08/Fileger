# Implementation Plan - Remove Cloud Connection Feature

The user wants to remove the "Cloud Connection" feature. To achieve this safely without breaking core file operations that might depend on cloud-related classes (even if unused), I will focus on removing all UI entry points.

## Proposed Changes

### [Component Name] UI - Floating Action Button

#### [MODIFY] [MainActivity.java](file:///C:/Users/lubha/Documents/BU/MAJOR PROJECT/Fileger/app/src/main/java/com/amaze/filemanager/ui/activities/MainActivity.java)
- Remove `cloudFab` from `initializeFabActionViews()`.
- Remove the click handling logic for `R.id.menu_new_cloud`.
- Remove any focus-related logic for `cloudFab`.

### [Component Name] UI - Navigation Drawer

#### [MODIFY] [Drawer.java](file:///C:/Users/lubha/Documents/BU/MAJOR PROJECT/Fileger/app/src/main/java/com/amaze/filemanager/ui/views/drawer/Drawer.java)
- Remove `CLOUDS_GROUP` and all logic related to adding cloud entries to the drawer.
- Specifically, remove the loop that iterates over `dataUtils.getAccounts()` to add Dropbox, Box, OneDrive, and Google Drive entries.

### [Component Name] UI - Settings

#### [MODIFY] [MainActivity.java](file:///C:/Users/lubha/Documents/BU/MAJOR PROJECT/Fileger/app/src/main/java/com/amaze/filemanager/ui/activities/MainActivity.java)
- Remove the `CloudSheetFragment` initialization and usage if it's only for the "New Cloud Connection" dialog.

## Verification Plan

### Manual Verification
- Deploy the app and verify that the "Cloud Connection" option is no longer visible in the FAB speed dial.
- Verify that there are no "Cloud" entries in the Navigation Drawer.
- Verify that core file manager functions (browsing local files, etc.) still work correctly.
