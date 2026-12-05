# Lesson 05 – Fetching Single Records

## 1. Add Edit Link to SmoothieCard

```jsx
import { Link } from "react-router-dom"
```

```jsx
<div className="buttons">
  <Link to={'/' + smoothie.id}>
    <i className="material-icons">edit</i>
  </Link>
</div>
```

- `Link` enables navigation without reloading the page.
- Each smoothie gets its own edit URL using its unique database ID.
- Example URL: `/3` – opens the record with ID `3`.

## 2. Imports and Setup in Update.js

```jsx
import { useNavigate, useParams } from "react-router-dom"
import { useEffect, useState } from "react"
import supabase from "../config/supabaseClient"
```

```jsx
const { id } = useParams()
const navigate = useNavigate()
```

- `useParams()` – extracts dynamic route parameters from the URL.
- `useNavigate()` – provides programmatic navigation.
- `id` identifies which smoothie needs to be fetched.

## 3. Form State

```jsx
const [title, setTitle] = useState('')
const [method, setMethod] = useState('')
const [rating, setRating] = useState('')
```

- Initially empty; populated after fetching the record.
- These states control the form inputs.

## 4. Fetch a Single Record

```jsx
useEffect(() => {
  const fetchSmoothie = async () => {
    const { data, error } = await supabase
      .from('smoothies')
      .select()
      .eq('id', id)
      .single()

    if (error) {
      navigate('/', { replace: true })
    }

    if (data) {
      setTitle(data.title)
      setMethod(data.method)
      setRating(data.rating)
      console.log(data)
    }
  }

  fetchSmoothie()
}, [id, navigate])
```

**Supabase query breakdown:**

- `.eq('id', id)` – filters records where the ID matches.
- `.single()` – expects one matching record and returns an object instead of an array.
- `[id, navigate]` – reruns the effect if either dependency changes.
- If fetching fails, redirects to the home page.
- If successful, stores the returned values in React state.

## 5. Pre-populate the Form

```jsx
<input
  type="text"
  id="title"
  value={title}
  onChange={(e) => setTitle(e.target.value)}
/>

<textarea
  id="method"
  value={method}
  onChange={(e) => setMethod(e.target.value)}
/>

<input
  type="number"
  id="rating"
  value={rating}
  onChange={(e) => setRating(e.target.value)}
/>

<button>Update Smoothie Recipe</button>
```

- Controlled inputs use React state as their source of truth.
- Fetched values automatically appear in the form.
- `onChange` allows the user to modify those values.
- The submit button is present, but the database update logic is not implemented yet.

## 6. Add CSS

Add the required styles for:

- `form`
- `form input, form textarea`
- `form button`
- `.smoothie-card .buttons` 
- `.smoothie-card i`
