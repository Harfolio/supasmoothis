# Lesson 02 – Connecting to Database

## 1. Create Supabase Project

- [Supabase Dashboard](https://supabase.com/dashboard)
- [Supabase Documentation](https://supabase.com/docs)

Create a project and get your **Project URL** and **Publishable Key** from the Connect / API settings.

## 2. Create Environment File

Create a `.env` file in the project root (same level as `package.json`).

```env
REACT_APP_SUPABASE_URL=your_project_url
REACT_APP_ANON_KEY=your_publishable_key
```

## 3. Install Supabase
https://supabase.com/docs/guides/getting-started/quickstarts/reactjs

```bash
npm install @supabase/supabase-js
```

## 4. Create Supabase Client

Create `config/supabaseClient.js` inside the `src` directory.

```text
src/
├── config/
│   └── supabaseClient.js
├── App.js
└── index.js
```

**supabaseClient.js**

```javascript
import { createClient } from '@supabase/supabase-js'

const supabaseUrl = process.env.REACT_APP_SUPABASE_URL
const supabaseKey = process.env.REACT_APP_ANON_KEY

const supabase = createClient(supabaseUrl, supabaseKey)

export default supabase
```

## 5. Connect Supabase in Home.js

Open `src/pages/Home.js` and import the Supabase client:

```jsx
import supabase from '../config/supabaseClient'
```

Inside the `Home` component, add:

```jsx
console.log(supabase)
```

This checks whether the Supabase client is connected and available.

```jsx
const Home = () => {
  console.log(supabase)

  return (
    <div className="page home">
      <h2>Home</h2>
    </div>
  )
}
```

Check the browser console to see the Supabase client object.

## 6. Restart Development Server

```bash
Ctrl + C
npm start
```

## Important
- Add `.env` to `.gitignore`.
- Never push `.env` to GitHub.
- Never expose the service role / secret key in frontend code.

