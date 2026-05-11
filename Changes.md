# What I Found

Before the fix, the auth flow stored `req.body.password` directly in MongoDB during signup. That meant the password field was plain text in the database, which falls into the plain text storage category.

After the fix, the live user record now stores the bcrypt hash `"$2b$10$Wbc8kaGKH9DzheQxkmF.4eDUNN7fp9pD9xRZtBaY6IS327XvoR6su"` for `test@example.com`.

# Root Cause

In `backend/controllers/authController.js`, the signup handler passes `password` straight into `User.create()` without hashing first. The login handler then compares the submitted password with the stored value using a direct string comparison.

# Why This Is Dangerous

Anyone with database access can read every user's password immediately. If the database is leaked, attackers can reuse those passwords on other services through credential stuffing, which can compromise email, banking, and work accounts that share the same password.

# What I Fixed

Before:

```js
const user = await User.create({
  email,
  password,
});

if (user.password !== password) {
  return res.status(401).json({ message: "Invalid credentials" });
}
```

After:

```js
const hashedPassword = await bcrypt.hash(password, 10);

const user = await User.create({
  email,
  password: hashedPassword,
});

const isMatch = await bcrypt.compare(password, user.password);
if (!isMatch) {
  return res.status(401).json({ message: "Invalid credentials" });
}
```

# Verification

The code now hashes passwords on signup and uses bcrypt comparison on login. The attached database screenshot shows the bcrypt-hashed password field, and the live database record now contains `"$2b$10$Wbc8kaGKH9DzheQxkmF.4eDUNN7fp9pD9xRZtBaY6IS327XvoR6su"` instead of plain text.
