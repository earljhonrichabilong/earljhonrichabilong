Hi 👋 My name is Earl Jhon Rich Abilong

BS Information Technology Student

- 🌍 I'm based in Calbayog City, Western Samar, Philippines
- ✉️ You can contact me at earljhonrichabilong7@gmail.com

<p align="left">  
<a href="https://www.oracle.com/java/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/java-colored.svg" alt="Java" title="Java" width="36" height="36" /></a><a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/javascript-colored.svg" alt="JavaScript" title="JavaScript" width="36" height="36" /></a><a href="https://www.python.org/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/python-colored.svg" alt="Python" title="Python" width="36" height="36" /></a><a href="https://www.typescriptlang.org/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/typescript-colored.svg" alt="TypeScript" title="TypeScript" width="36" height="36" /></a><a href="https://www.php.net/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/php-colored.svg" alt="PHP" title="PHP" width="36" height="36" /></a><a href="https://code.visualstudio.com/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/visualstudiocode-colored.svg" alt="VS Code" title="VS Code" width="36" height="36" /></a><a href="https://www.sublimetext.com/index2" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/sublimetext-colored.svg" alt="Sublime Text" title="Sublime Text" width="36" height="36" /></a><a href="https://developer.mozilla.org/en-US/docs/Glossary/HTML5" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/html5-colored.svg" alt="HTML5" title="HTML5" width="36" height="36" /></a><a href="https://reactjs.org/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/react-colored.svg" alt="React" title="React" width="36" height="36" /></a><a href="https://www.mysql.com/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/mysql-colored.svg" alt="MySQL" title="MySQL" width="36" height="36" /></a>  
</p>  

### Socials

<p align="left">
  <a href="https://www.github.com/earljhonrichabilong" target="_blank" rel="noreferrer">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/github-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/github.svg" />
      <img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/github.svg" width="32" height="32" alt="GitHub" title="GitHub" />
    </picture>
  </a>
  <a href="https://www.facebook.com/" target="_blank" rel="noreferrer">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/facebook-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/facebook.svg" />
      <img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/socials/facebook.svg" width="32" height="32" alt="Facebook" title="Facebook" />
    </picture>
  </a>
</p>

<a href="https://www.github.com/earljhonrichabilong" target="_blank" rel="noreferrer"><img  
src="https://img.shields.io/github/followers/earljhonrichabilong?logo=github&style=for-the-badge&color=0891b2&labelColor=000000" /></a>

// Requirement 3: Arrow function 1 & Requirement 2: Spread operator on objects
const mergeObj = (obj1, obj2) => ({ ...obj1, ...obj2 });

// Requirement 3: Arrow function 2
const printObj = (obj) => console.log(obj);

// Requirement 1: Object literal 1
const baseInfo = { name: "Goy", role: "Jungler" };

// Requirement 1: Object literal 2
const extraInfo = { location: "Calbayog", status: "Active" };

const fullUser = mergeObj(baseInfo, extraInfo);
printObj(fullUser);// Requirement 1: Class 3 & Requirement 2: Inheritance
class Square extends Shape {

// Requirement 1: Class 1
class Shape {
  // Requirement 3: Polymorphism base method
  draw() { return "Drawing a shape."; 
}

// Requirement 1: Class 2 & Requirement 2: Inheritance
class Circle extends Shape {

  // Requirement 3: Polymorphism overridden method 2
  draw() { return "Drawing a square."; }
}

// Requirement 4: Object instance 1
const s1 = new Shape();
// Requirement 4: Object instance 2
const s2 = new Circle();
// Requirement 4: Object instance 3
const s3 = new Square();

console.log(s1.draw());
console.log(s2.draw());
console.log(s3.draw());

