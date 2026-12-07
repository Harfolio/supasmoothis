# Lesson 08 – Updating Local State

## 1. Create Delete Handler in Home.js

```jsx
const handleDelete = (id) => {
    setSmoothies(prevSmoothies => {
        return prevSmoothies.filter(sm => sm.id !== id)
    })
}
```

- Handles the UI update after a smoothie is deleted.
- `setSmoothies()` updates the local state.
- `prevSmoothies` represents the previous state.
- `.filter()` creates a new array excluding the smoothie with the matching ID.
- React re-renders the component when the state changes.

## 2. Pass Callback to SmoothieCard

```jsx
{smoothies.map(smoothie => (
    <SmoothieCard 
        key={smoothie.id} 
        smoothie={smoothie} 
        onDelete={handleDelete}
    />
))}
```

- Passes `handleDelete` from the parent component (`Home`) to the child component (`SmoothieCard`).
- `smoothie` contains the individual smoothie data.
- `onDelete` allows the child component to notify the parent when deletion succeeds.
- `key` helps React identify individual elements in the list.

## 3. Receive Callback in SmoothieCard.js

```jsx
const SmoothieCard = ({ smoothie, onDelete }) => {
```

- Receives `onDelete` as a callback prop from `Home`.
- Allows `SmoothieCard` to trigger the parent's state update.

## 4. Update Local State After Deletion

Inside the `handleDelete` function in `SmoothieCard.js`:

```jsx
const { data, error } = await supabase
    .from('smoothies')
    .delete()
    .eq('id', smoothie.id)
    .select()

if (error) {
    console.log(error)
}

if (data) {
    onDelete(smoothie.id)
}
```

- First deletes the smoothie from the Supabase database.
- If deletion succeeds, calls `onDelete()` with the deleted smoothie's ID.
- The parent component receives the ID and updates its local state.
- React automatically re-renders the list without the deleted smoothie.

## 5. Data Flow

1. User clicks the delete icon in `SmoothieCard`.
2. `handleDelete` sends a DELETE request to Supabase.
3. Supabase deletes the matching record.
4. `onDelete(smoothie.id)` calls the parent's handler.
5. `handleDelete` in `Home.js` filters out the deleted smoothie.
6. React re-renders the UI with the updated state.

