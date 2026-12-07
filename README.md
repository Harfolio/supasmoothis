# Lesson 07 – Deleting Records

## 1. Import Supabase Client

```jsx
import supabase from "../config/supabaseClient"
```

- Imports the configured Supabase client to interact with the database.

## 2. Create Delete Handler

```jsx
const handleDelete = async () => {

    const [ data, error ] = await supabase
        .from('smoothies')
        .delete()
        .eq('id', smoothie.id)
        .select()

    if (error) {
        console.log(error)
    }

    if (data) {
        console.log(data)
    }
}
```

- `async` allows the function to wait for the database operation.
- `.delete()` – deletes the matching record.
- `.eq('id', smoothie.id)` – targets the smoothie using its unique ID.
- `.select()` – returns the deleted record.
- Logs the error if deletion fails or the returned data if successful.

## 3. Add Delete Button

```jsx
<i className="material-icons" onClick={handleDelete}>delete</i>
```

- Adds a delete icon to each smoothie card.
- `onClick={handleDelete}` calls the delete handler when clicked.
- Passes the current smoothie ID through `smoothie.id` inside the handler.

## 4. Current Limitation

- The record is successfully deleted from the Supabase database.
- However, the deleted smoothie card remains visible in the UI because the page doesn't automatically re-render.
- The current implementation only logs the returned data.
- Updating the UI after deletion will be covered in the next lesson.