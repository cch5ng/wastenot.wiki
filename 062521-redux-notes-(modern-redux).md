# syntax notes

* from a *Slice.js file, export the reducers like `export default *Slice.reducer`

* from *Slice.js file, export the synchronous actions like export const {<actionName>} = *Slice.actions

(where synchronous actions are named within the createSlice() resulting reducers section)