# 📘 Markdown Guide for Writing Knowledge Documents

This guide explains how to write documentation using **Markdown (.md)**.
Markdown is widely used in **GitHub documentation, knowledge bases, and technical blogs**.

---

# 1️⃣ Headings (Tiêu đề)

Use `#` to create headings.

```md
# Heading 1
## Heading 2
### Heading 3
#### Heading 4
```

Example:

# Heading 1

## Heading 2

### Heading 3

---

# 2️⃣ Paragraphs (Đoạn văn)

Just write text normally.

```md
This is a paragraph.

This is another paragraph.
```

---

# 3️⃣ Bold and Italic

```md
**bold text**

*italic text*

***bold italic***
```

Example:

**bold text**

*italic text*

***bold italic***

---

# 4️⃣ Lists (Danh sách)

### Bullet List

```md
- Java
- Spring Boot
- Kafka
- Redis
```

Example:

* Java
* Spring Boot
* Kafka
* Redis

---

### Number List

```md
1. Install Java
2. Install Maven
3. Run project
```

Example:

1. Install Java
2. Install Maven
3. Run project

---

# 5️⃣ Code Blocks

Use triple backticks.

````md
```java
public class Hello {
    public static void main(String[] args){
        System.out.println("Hello");
    }
}
```
````

Example:

```java
public class Hello {
    public static void main(String[] args){
        System.out.println("Hello");
    }
}
```

You can specify language:

```
java
bash
python
json
yaml
sql
```

---

# 6️⃣ Inline Code

Use single backticks.

```md
Use `ThreadLocal` to store thread-specific variables.
```

Example:

Use `ThreadLocal` to store thread-specific variables.

---

# 7️⃣ Links

```md
[Google](https://google.com)
```

Example:

[Google](https://google.com)

---

# 8️⃣ Internal Links (Link trong repo)

```md
[Java Guide](../java/README.md)
```

Example:

[Java Guide](../java/README.md)

---

# 9️⃣ Images

```md
![diagram](image.png)
```

Example:

![diagram](https://via.placeholder.com/300)

---

# 🔟 Tables

```md
| Feature | HashMap | ConcurrentHashMap |
|------|------|------|
| Thread Safe | ❌ | ✅ |
| Performance | Fast | Slightly slower |
```

Example:

| Feature     | HashMap | ConcurrentHashMap |
| ----------- | ------- | ----------------- |
| Thread Safe | ❌       | ✅                 |
| Performance | Fast    | Slightly slower   |

---

# 1️⃣1️⃣ Block Quotes

```md
> This is a quote
```

Example:

> This is a quote

Useful for notes or warnings.

---

# 1️⃣2️⃣ Horizontal Line

```md
---
```

Example:

---

Used to separate sections.

---

# 1️⃣3️⃣ Task Lists

```md
- [x] Learn Markdown
- [ ] Write documentation
- [ ] Share knowledge
```

Example:

* [x] Learn Markdown
* [ ] Write documentation
* [ ] Share knowledge

---

# 1️⃣4️⃣ Table of Contents (Manual)

You can create a simple table of contents.

```md
## Contents

- Headings
- Lists
- Code Blocks
- Tables
```

Example:

## Contents

* Headings
* Lists
* Code Blocks
* Tables

---

# 1️⃣5️⃣ Best Practices for Knowledge Documentation

When writing technical knowledge:

• Use clear headings
• Avoid long paragraphs
• Use bullet points
• Add code examples
• Add diagrams when necessary
• Add interview questions

Example structure:

```
# Title

## Question

## Short Answer

## Why

## How It Works

## Example

## Pitfalls

## Interview Questions
```

---

# 📚 Useful Markdown Resources

Official Markdown Guide:

https://www.markdownguide.org/

GitHub Markdown:

https://docs.github.com/en/get-started/writing-on-github

---

# 🚀 Goal

After learning Markdown, you will be able to:

* Write technical documentation
* Create GitHub knowledge bases
* Document engineering systems
* Write developer guides
