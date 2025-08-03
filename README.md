# Exercise 1: Complex Branching with Interactive Rebase

```sh
# -------------------------------
# Merge feature-cart into master
# -------------------------------

$ git merge feature-cart
Updating bd48632..0510ec0
Fast-forward
 app.js  | 2 ++
 cart.js | 3 +++
 2 files changed, 5 insertions(+)
 create mode 100644 cart.js

# Screenshot:
# https://prnt.sc/aZUxamnqeXbO

# -------------------------------
# Git log after merging (graph view)
# -------------------------------

$ git log --graph --oneline
* 0510ec0 (HEAD -> master, feature-cart) Resolving conflict in app.js file
* 6a460db Implementing cart logic in cart.js file
* bd48632 Implementing content in app.js file
* 718bc93 Initial commit

# Screenshot:
# https://prnt.sc/ZRM5Q4NdPx3U
