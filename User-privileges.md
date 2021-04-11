#  User roles
The existing user roles are: "User", "Collaborator", "Admin", "RestrictedUser". Unauthenticated users do not have a special role in the database.

# Privileges
## Posts
Any logged in user can leave reviews and questions, besides restricted users. A user can modify and delete only their posts, with the exception of admin users, which have absolute privileges over any post (under certain guidelines).

## Categories
Only administrators have privileges over categories.

## Products
1. Admin: full privileges on all products
2. Collaborator: full privileges on their products
3. Users and RestrictedUsers: read privileges on all products

## Profile
1. Admin: full privileges on all profiles
2. Collaborator, Users and RestrictedUsers: full privileges on their profiles, limited read privileges on other profiles

## Order\OrderContents
1. Admin: full privileges on all orders (under certain guidelines)
2. Collaborator: can edit and delete orders for their products, only on their products
3. Users and RestrictedUsers: can place new orders and edit their cart

## User roles
Admins can ban certain users from leaving posts. Restricted users can still shop on the site.