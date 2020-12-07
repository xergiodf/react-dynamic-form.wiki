# Multi-step form Project Plan

### Resources
 - 3 developers
 - 2 weeks for first iteration

### First iteration goals
- [ ] Build product requirements UI dynamically
- [ ] Implement Steps/Pagination dynamically
- [ ] Build a form state, validation and submission internal flow

## Milestones

Initially I created a project in Github using a Basic Kanban board, but I realize I would invest too much time in this for the challenge.

In a real scenario (besides what's stated here) I'd complement this with a sprint, each milestone would be an Epic and each task of a Milestone would be a Story with appropriate task description.

### Prerequisites (or Task #2)
- [ ] Create a simple Mock-up API based on this design. Information should come as JSON.

### 1. User Interface
- [ ] Create dynamic form layout/container and Screen component: Using UI components folder put together what will end up being the form container. Make the design to be horizontal and vertically centered.
- [ ] Create dynamic Form Question component: Using the UI components, create a component that will render a Form Question based on field type and other props.
- [ ] Create dynamic Pagination Component: Using the UI components create a component with 2 buttons, Back (showing previous fields) and Next (submitting current fields and moving to the next page). Back shouldn't be present if form is it's first page.

### 2. State management
- [ ] Create a Global Store for handling form state: Create a FormContext component. Create a reducer to handle data and manage using the `useReducer` hook. Pass state and dispatch function down the component tree using the created Context.

**Proposed state structure**
```
{
  userResponses: [
    formId: number
    sectionId: number
    questionId: number
    value: string
  ],
  formState: {
    currentStep: number
    steps: number
    isPageSubmitted: boolean
    isPageValid: boolean
    isFormValid: boolean
  }
}
```
- [ ] Create field level validation: Based on field rules, after "touching" the fields, it should be highlighted with error if the field was required and value is empty. 
- [ ] Create flow submission function: When the form is valid (all pages are valid, based on required field per page), prepare the state information and POST it to an API.

### 3. User Experience
- [ ] Sync current state with a temporary data storage: On every state update, sync-it with LocalStorage (create a hook for this).
- [ ] Sync with Backend API for draft save: On every state update, sync-it with the backend API for saving a draft for user responses. This could prevent data mismatch if the user has another session.

## Questions for Product Team

- Will this require a user to be signed up in some kind of dashboard? Do we need to plan User Authentication and Authorization?
- Do we need to present the final result somehow? Ex: Adding a download link to a PDF, or present inline in the website.
- How to present the `hide/show` components? Under it's dependent component or somewhere arbitrary?
- Will the form support different internal layout/distribution? Ex: One column vs 2 Column.
- What other types of field will the form support? Ex: images, videos, voice, etc...