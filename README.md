# Lesson 06 – Updating Records

## 1. Add Form Error State

```jsx
const [formError, setFormError] = useState(null)
```

- Stores an error message when form validation or the database update fails.
- Initially set to `null` because there are no errors.

## 2. Handle Form Submission

```jsx
const handleSubmit = (e) => {
    e.preventDefault()

    if (!title || !method || !rating) {
        setFormError('Please fill in all the fields correctly')
        return
    }
}
```

- `e.preventDefault()` prevents the browser from refreshing the page.
- Checks whether all three fields have values.
- `return` stops execution if validation fails.

## 3. Connect the Handler to the Form

```jsx
<form onSubmit={handleSubmit}>
```

- Calls `handleSubmit` whenever the form is submitted.

## 4. Display Form Errors

```jsx
{formError && <p className="error">{formError}</p>}
```

- Uses conditional rendering to display the error only when `formError` contains a message.

## 5. Update the Record in Supabase

Replace the earlier `handleSubmit` with the asynchronous version:

```jsx
const handleSubmit = async (e) => {
    e.preventDefault()

    if (!title || !method || !rating) {
        setFormError('Please fill in all the fields correctly')
        return
    }

    const { data, error } = await supabase
        .from('smoothies')
        .update({ title, method, rating })
        .eq('id', id)
        .select()

    if (error) {
        setFormError('Please fill in all the fields correctly')
    }

    if (data) {
        setFormError(null)
        navigate('/')
    }
}
```

**Supabase query breakdown:**

- `.from('smoothies')` – selects the `smoothies` table.
- `.update({ title, method, rating })` – updates the specified columns.
- `.eq('id', id)` – targets the record matching the current URL ID.
- `.select()` – returns the updated record.

- If an error occurs, displays an error message.
- If the update succeeds, clears the error and redirects to the home page using `navigate('/')`.