# BlogCraft – Application Pages

## Navigation and Access

**Navbar (all pages):** Logo, Home, Write, My Posts, Login/Register or Logout

| Page | Who can use it |
|---|---|
| Home, Post Detail | Everyone |
| Editor, My Posts | Logged-in users only |
| Login / Register | Logged-out users |

Users can edit or delete only their own posts. The server must enforce this rule.

## 1. Home Page (Post List)

Displays all published blog posts, newest first.

- Search bar (by title or author)
- Category filter
- Post cards:
  - Post image
  - Post title
  - Author name
  - Published date
  - Short description
  - Read More button
- Pagination or Load More
- "No posts found" message

## 2. Post Detail Page

Displays the complete information about a selected post.

- Blog title
- Featured image
- Author details
- Published date
- Category and reading time
- Full blog content
- Back to Home button

## 3. Editor Page (Write)

Allows users to create and edit blog posts.

- Title field
- Short description
- Category
- Content editor with formatting toolbar
- Featured image upload
- Preview
- Save Draft button
- Publish button
- Warning before leaving with unsaved changes

## 4. My Posts Page

Displays and manages the logged-in user's posts.

- Published and Drafts tabs
- View, Edit and Delete options
- Confirmation before deleting
- "Write your first post" button when the list is empty

## 5. Login / Register Page

Allows users to create an account and log in.

### Register

- Name
- Email
- Password
- Confirm password
- Register button

### Login

- Email
- Password
- Login button
- Forgot Password link (sends a reset link by email)

Both forms show error messages for invalid input and include a link to switch to the other form.