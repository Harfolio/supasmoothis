# Lesson 04 – Adding New Records

## 1. Set Up the Create Page

- Open the existing `src/pages/Create.js`.
- Import the required hooks and modules:

```jsx
import { useState } from 'react'
import { useNavigate } from 'react-router-dom'
import supabase from '../config/supabaseClient'
```

- Use `useNavigate()` to redirect after successfully adding a record.

## 2. Create Form State

Create state variables to store the form inputs and validation errors:

```jsx
const [title, setTitle] = useState('')
const [method, setMethod] = useState('')
const [rating, setRating] = useState('')
const [formError, setFormError] = useState(null)
```

## 3. Build the Form

- Add input fields for `title`, `method`, and `rating`.
- Use a textarea for the method.
- Connect each field to its state using `value` and `onChange`.
- Add a submit button to create the smoothie.
  
```jsx
<form onSubmit={handleSubmit}>
  {/* Form inputs */}

  <button>Add New Smoothie</button>
  {formError && <p className="error">{formError}</p>}
</form>
```

## 4. Handle Form Submission

Create an asynchronous `handleSubmit` function.

- Use `e.preventDefault()` to prevent the page from reloading.
- Validate that all fields are filled.
- Display an error if any field is missing.
- Insert the new record into the Supabase `smoothies` table:

```jsx
const handleSubmit = async (e) => {
  e.preventDefault()

  if (!title || !method || !rating) {
    setFormError('Please fill in all the fields')
    return
  }

  const { data, error } = await supabase
    .from('smoothies')
    .insert([{ title, method, rating }])
    .select()
}
```

## 5. Handle the Response

- If an error occurs, log it and display an error message.
- If data is returned:
  - Clear the form error.
  - Log the inserted record.
  - Navigate back to the home page using `navigate('/')`.
```jsx
  if (error) {
    console.log(error)
    setFormError('Please fill in all the fields correctly')
  }

  if (data) {
    console.log(data)
    setFormError(null)
    navigate('/')
  }
```

## 6. Display Form Errors

Conditionally render the error message:

```jsx
{formError && <p className="error">{formError}</p>}
```

## 7. Style the Form
Add the required styles for:

- `.create`
- `form`
- `input`
- `textarea`
- `button`
- `.error`