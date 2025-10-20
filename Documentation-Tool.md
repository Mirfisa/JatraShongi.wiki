
# Documentation Tool: TypeDoc

## Introduction

### 1. What is TypeDoc?
TypeDoc is an open-source documentation generator for TypeScript projects. It reads your  
TypeScript source code, understands the types, and parses the JSDoc comments to produce a  
complete HTML documentation website. It is the most popular tool for this purpose and serves  
the same role for TypeScript that Sphinx does for Python.

---

### 2. How it Works
TypeDoc inspects your code to understand its structure, including modules, functions, classes,  
and types. It then combines this information with the descriptions you provide in JSDoc  
comments (/** ... */) to build a navigable, cross-referenced documentation site.

---

## Installation & Usage

### 1. Instruction video on how to use typedoc:
Here’s a link that shows how to install and use typedoc:  
TypeDoc Crash Course - TypeScript Documentation Generator 
https://www.youtube.com/watch?v=yOBG_56S7So&t=802s

---

### 2. How to install TypeDoc?
You can add TypeDoc to your project using npm (Node Package Manager). i.e. node.js. If you  
don’t have it installed follow this tutorial.  
[**How to Install Node.js on Windows 11 | Amit Thinks | Updated 2025**]
(https://www.youtube.com/watch?v=lt5D2EWZMN0)

Then in the terminal paste the below code.  
```bash
npm install typedoc --save-dev
```

---

### 3. How to generate documentation?
Once installed, you can run TypeDoc from your terminal, telling it where your source files are  
and where to put the generated documentation (e.g., in a docs folder).  

```bash
npx typedoc --out docs yourfile.ts
```

This command tells TypeDoc to process the files in the src directory and output the HTML site to  
the docs directory.
<br><br><img width="280" height="130" alt="image" src="https://github.com/user-attachments/assets/456c4616-d98b-4c6f-b2fd-6235d285908a" />  
<br>You will see a new folder made which will contain your html file with 
documentation.
---

### ⚠️ Note:
YOU MAY FACE PROBLEM DURING GENERATING DOCUMENTATION FOR THE 
FIRST TIME IF YOUR PC HAS EXECUTION POLICY. IN THAT CASE OPEN POWERSHELL 
WITH ‘RUN AS ADMINISTRATOR’. Then paste the below code:
```powershell
Set-ExecutionPolicy RemoteSigned
```

---

## Source Code Example
Here are the source codes of three TypeScript files with JSDoc comments that TypeDoc will  
process.  

### **main.ts**
TypeScript
<br><br><img width="497" height="208" alt="image" src="https://github.com/user-attachments/assets/152d61ff-e454-4d97-bc3d-7da99a9748ab" />
  

### **summation.ts**
TypeScript
<br><br><img width="473" height="214" alt="image" src="https://github.com/user-attachments/assets/7e1dc211-d971-4eca-ad3a-710142269c27" />
  

### **subtraction.ts**
TypeScript 
<br><br><img width="524" height="228" alt="image" src="https://github.com/user-attachments/assets/958049ea-3a67-4ac5-98a0-93f7cc99fb86" />
 

---

## Produced Documentation
<br><br><img width="1277" height="687" alt="image" src="https://github.com/user-attachments/assets/3147c120-67d2-4966-8db9-ac1bfb152d55" />

<br><br><img width="1292" height="750" alt="image" src="https://github.com/user-attachments/assets/56e2c2c6-0a10-42cb-8148-fe265ad88fd0" />

  

---

## Pros & Cons of TypeDoc

### 1. Why TypeDoc?
- Automatic Type Recognition: It leverages TypeScript's type system, so you don't need  
  to manually declare types in your comments (@param {number}). This is its biggest  
  advantage.  
- Automatic Document Generation: Generates a modern, searchable, and  
  easy-to-navigate website with zero configuration.  
- Extensibility: Can be extended with plugins and themes to customize the output.  
- Cross-referencing: Automatically links between different parts of your codebase in the  
  documentation.  
- Multiple Output Formats: Can export documentation as HTML or a structured JSON  
  file for other uses.  

---

### 2. Why not TypeDoc?
- TypeScript Only: It is designed specifically for TypeScript and does not work on plain  
  JavaScript projects (for which you would use the original JSDoc tool).  
- Learning Curve: While basic usage is simple, mastering its configuration options and  
  custom themes can take time.  
- Less Suited for Prose: Like Sphinx, it is primarily for API documentation. For projects  
  requiring extensive tutorials or narrative guides, a tool like Docusaurus might be a better  
  fit.  

