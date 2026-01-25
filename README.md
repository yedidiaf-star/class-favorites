# Class Favorites

Welcome to the **Class Favorites** repository!  

This repository is designed as an exercise and demonstration for learning the basics of **Git** and **GitHub** in a classroom setting.

---

# Purpose

The main goals of this repository are to:

- Practice creating and cloning repositories.
- Learn how to make commits and push changes to GitHub.
- Understand branching and merging.
- Collaborate with classmates on a shared project.
- Share and showcase each student's favorite things (movies, books, hobbies, etc.) as a simple example.

---

# Repository Structure

The repository is organized simply for demonstration purposes:

```
class-favorites/
├── README.md           # This file
├── favorites/          # Folder to add individual favorite items
│   ├── student1.md
│   ├── student2.md
│   └── ...
└── CONTRIBUTING.md     # Optional guide for contributions
```

Each student can create their own Markdown file in the `favorites/` folder and add a few of their favorite items with short descriptions.

---

# How to Use

1. **Clone the repository**:

```bash
git clone https://github.com/your-username/class-favorites.git
```

2. **Create your own favorite file** in the `favorites/` folder:

```bash
cd class-favorites/favorites
touch yourname.md
```

3. **Add your favorite items** in Markdown format:

```markdown
# My Favorites

## Movies
- Movie 1
- Movie 2

## Books
- Book 1
- Book 2
```

4. **Commit and push your changes**:

```bash
git add favorites/yourname.md
git commit -m "Add my favorite items"
git push origin main
```

---

# Learning Outcomes

By working with this repository, students will gain experience with:

- Basic Git commands (`clone`, `add`, `commit`, `push`, `pull`)
- Branching and merging changes
- Collaborating on GitHub repositories
- Writing simple Markdown documentation

---

# Contributions

Everyone in the class is encouraged to contribute their own favorite items. Be sure to:

- Use your own Markdown file
- Follow the structure of existing files
- Commit and push your changes regularly

---

# License

This repository is for educational purposes and does not require a license.
