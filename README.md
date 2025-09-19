# oddball-code-challenge-repo-1758310834167-bergman-frontend

# Coding Challenge

## Problem Description
Josh, welcome to the coding challenge for the FrontEnd position. This task will test your skills as a developer at a senior level. You will be required to create a simple tea recipe application that allows users to view and add tea recipes, showcasing your ability to design and implement a user-friendly interface.

## Requirements
1. Implement a user interface that displays a list of tea recipes.
2. Allow users to add a new tea recipe with a name and description.
3. Each recipe should have a button to "like" it, which increments a like counter.
4. Ensure that the application is responsive and accessible.
5. Use local storage to persist the tea recipes and their like counts.

## Technical Specifications  
- Use React for building the user interface.
- CSS or a CSS framework like Bootstrap for styling.
- Use functional components and hooks (useState, useEffect).
- The application should be mobile-friendly.

## Starter Files

### File 1: `App.js`
```javascript
import React, { useState, useEffect } from 'react';
import RecipeList from './RecipeList';
import RecipeForm from './RecipeForm';
import './App.css';

const App = () => {
  const [recipes, setRecipes] = useState([]);

  useEffect(() => {
    const storedRecipes = JSON.parse(localStorage.getItem('teaRecipes')) || [];
    setRecipes(storedRecipes);
  }, []);

  const addRecipe = (recipe) => {
    setRecipes([...recipes, recipe]);
  };

  const likeRecipe = (index) => {
    const newRecipes = [...recipes];
    newRecipes[index].likes += 1;
    setRecipes(newRecipes);
  };

  useEffect(() => {
    localStorage.setItem('teaRecipes', JSON.stringify(recipes));
  }, [recipes]);

  return (
    <div className="App">
      <h1>Tea Recipe App</h1>
      <RecipeForm addRecipe={addRecipe} />
      <RecipeList recipes={recipes} likeRecipe={likeRecipe} />
    </div>
  );
};

export default App;
```

### File 2: `RecipeList.js`  
```javascript
import React from 'react';

const RecipeList = ({ recipes, likeRecipe }) => {
  return (
    <div>
      <h2>Recipe List</h2>
      <ul>
        {recipes.map((recipe, index) => (
          <li key={index}>
            <h3>{recipe.name}</h3>
            <p>{recipe.description}</p>
            <button onClick={() => likeRecipe(index)}>Like ({recipe.likes})</button>
          </li>
        ))}
      </ul>
    </div>
  );
};

export default RecipeList;
```

### File 3: `RecipeForm.js`  
```javascript
import React, { useState } from 'react';

const RecipeForm = ({ addRecipe }) => {
  const [name, setName] = useState('');
  const [description, setDescription] = useState('');

  const handleSubmit = (e) => {
    e.preventDefault();
    const newRecipe = { name, description, likes: 0 };
    addRecipe(newRecipe);
    setName('');
    setDescription('');
  };

  return (
    <form onSubmit={handleSubmit}>
      <input 
        type="text" 
        value={name} 
        onChange={(e) => setName(e.target.value)} 
        placeholder="Tea Name" 
        required 
      />
      <textarea 
        value={description} 
        onChange={(e) => setDescription(e.target.value)} 
        placeholder="Tea Description" 
        required 
      />
      <button type="submit">Add Recipe</button>
    </form>
  );
};

export default RecipeForm;
```

## Sample Data
Here’s an example of how the local storage data might look in JSON format:
```json
[
  {
    "name": "Green Tea",
    "description": "A refreshing beverage made from green tea leaves.",
    "likes": 0
  },
  {
    "name": "Earl Grey",
    "description": "A black tea flavored with oil of bergamot.",
    "likes": 0
  }
]
```

## Evaluation Criteria
- Code quality and structure.
- Proper use of React hooks.
- User interface design and usability.
- Responsiveness and accessibility of the application.
- Functionality as specified in the requirements.

## Submission Instructions
- Submit your completed application as a ZIP file containing the entire project directory.
- Ensure that all necessary files are included and that it can be run with `npm start`.
- Include a README file with instructions for running the application.