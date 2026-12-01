

# Lesson 03 – Fetching Data

## 1. Create Table in Supabase

- Open **Table Editor** in Supabase.
- Create a table named `smoothies`.
- Add the following columns:
  - `title`
  - `method`
  - `rating`
- Save the table and insert some sample records.

## 2. Fetch Data in Home.js

Import `useState` and `useEffect`:

```jsx
import { useEffect, useState } from 'react'
import supabase from '../config/supabaseClient'
```

Create state variables:

```jsx
const [fetchError, setFetchError] = useState(null)
const [smoothies, setSmoothies] = useState(null)
```

Use `useEffect` to fetch data when the component loads:

```jsx
useEffect(() => {
  const fetchSmoothies = async () => {
    const { data, error } = await supabase
      .from('smoothies')
      .select()

    if (error) {
      setFetchError('Could not fetch the smoothies')
      setSmoothies(null)
      console.log(error)
    }

    if (data) {
      setSmoothies(data)
      setFetchError(null)
    }
  }

  fetchSmoothies()
}, [])
```

Display the fetched records:

```jsx
{fetchError && <p>{fetchError}</p>}

{smoothies && (
  <div className="smoothies">
    {smoothies.map(smoothie => (
      <p key={smoothie.id}>{smoothie.title}</p>
    ))}
  </div>
)}
```

## 3. Create SmoothieCard Component

Create a `components` folder inside `src`.

Create `src/components/SmoothieCard.js`:

```jsx
const SmoothieCard = ({ smoothie }) => {
  return (
    <div className="smoothie-card">
      <h3>{smoothie.title}</h3>
      <p>{smoothie.method}</p>
      <div className="rating">
        {smoothie.rating}
      </div>
    </div>
  )
}

export default SmoothieCard
```

## 4. Use SmoothieCard in Home.js

Import the component:

```jsx
import SmoothieCard from '../components/SmoothieCard'
```

Replace the previous list rendering with:

```jsx
{smoothies && (
  <div className="smoothies">
    <div className="smoothie-grid">
      {smoothies.map(smoothie => (
        <SmoothieCard
          key={smoothie.id}
          smoothie={smoothie}
        />
      ))}
    </div>
  </div>
)}
```

## 5. Add CSS

Add the required styles for:

- `.smoothies`
- `.smoothie-grid`
- `.smoothie-card`
- `.rating`

