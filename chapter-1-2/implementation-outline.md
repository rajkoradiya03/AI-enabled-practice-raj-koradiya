## Implementation outline

### **Front-end Part**:

- Add a pop-up to add bookmark, user can add name and note to bookmark, by default suggest name and note based on cell value and context, file located in /src/component/bookmark/add-pop-up-component.tsx.
- Add side panel to show bookmark list, file located in /src/component/bookmark/side-panel-component.tsx.
- Add functionality to jump to bookmark, by clicking on bookmark in side panel or by using keyboard shortcut, file located in /src/component/bookmark/side-panel-component.tsx.
- Add functionality to share bookmark with other users, file located in /src/component/bookmark/share-bookmark-component.tsx.
- Be sure that all styling and UI should be same as google sheet.
- be sure that UI is responsive for all devices.

### **Back-end Part**:

- Create controller to handler bookmark request, file located in /src/controller/bookmark-controller.ts.
- Add methods for add bookmark, delete bookmark, update bookmark, get bookmark, share bookmark, archive bookmark.
- Add service to fetch user whom bookmark is shared, file located in /src/service/user-service.ts.
- Create model and entity for bookmark to store bookmark data and shared bookmark metadata in database, file located in /src/model/bookmark-model.ts and /src/entity/bookmark-entity.ts.
- Insure that apply constraint between entity for quickly get bookmark data.

### **Integration and Testing**:

- Implement backend APIs in frontend components.
- Insure that backend send proper response to frontend.
- Write playwright test cases to verify this functionality end to end on the headed browser.
- Write unit test cases in both frontend and backend.
