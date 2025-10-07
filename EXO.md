# Tâche

Pour cette évaluation, vous allez créer une calculatrice en React. Des extraits de code vous sont fournis et votre tâche consiste à les utiliser, ainsi que votre code, pour créer une application de calculatrice capable d'effectuer les quatre opérations mathématiques de base : addition, soustraction, multiplication et division.

## Avant de commencer

Si vous exécutez la commande « npm start » avant de modifier le code de cette tâche, vous recevrez une notification dans le terminal du laboratoire de code indiquant *« webpack compilé avec succès »*.

Vous êtes maintenant prêt à travailler sur votre application. Suivez les commentaires dans le code ! Ce sont vos instructions pour que l'application fonctionne. Par exemple, une fois les importations ajoutées, vous devriez pouvoir diffuser l'application. Si vous avez encore du travail à faire, l'application devrait au moins s'afficher dans le navigateur.

**Étape 1**

Dans cette évaluation, votre objectif est de créer une application de calculatrice simple.

L'application doit être entièrement fonctionnelle. Cependant, comme le fichier App.css n'est pas présent à la racine, vous devez l'ajouter avec le code suivant :
```css
* {
font-family: sans-serif;
}
input,
button {
font-size: 20px;
padding: 10px;
border-radius: 5px;
}
input {
display: block;
margin-bottom: 20px;
}
button {
border: 1px solid gray;
background: whitesmoke;
margin-right: 5px;
}
button:nth-last-child(2),
button:nth-last-child(1) {
background: tomato;
color: white; }
```

**Étape 2.**
Voici le code de départ de l'application :
```jsx
import {
useState,
useRef
} from "react";
import "./App.css";

function App() {
const inputRef = useRef(null);
const resultRef = useRef(null);
const [result, setResult] = useState(0);

function plus(e) {
e.preventDefault();
setResult((result) => result + Number(inputRef.current.value));
};

function minus(e) {
// Ajouter le code de la fonction moins
};

function times(e) {
// Ajouter le code de la fonction plus
};

function divide(e) {
// Ajouter le code de la fonction divide
};

function resetInput(e) {
// Ajouter le code de la fonction resetInput
};

function resetResult(e) {
// Ajouter le code de la fonction resetResult
};

return (
<div className="App">
<div>
<h1>Calculatrice la plus simple</h1>
</div>
<form>
<p ref={resultRef}>
{/* Ajouter la valeur du total actuel */}
</p>
<input
pattern="[0-9]"
ref={inputRef}
type="number"
placeholder="Saisir un nombre"
/>
<button onClick={plus}>add</button>
{/* Ajouter le bouton Soustraire */}
{/* Ajouter le bouton Multiplier */}
{/* Ajouter le bouton Diviser */}
{/* Ajouter le bouton Réinitialiser la saisie */}
{/* Ajouter le bouton Réinitialiser le résultat */}
</form>
</div>
);
}

export default App; Votre objectif est d'utiliser ce code initial et de l'étendre avec les éléments manquants pour créer l'application.
- `Addition (plus)` : Cette fonction est déjà fournie. Elle ajoute la valeur du champ de saisie au résultat actuel.
- `Soustraction (moins)` : Implémentez cette fonction pour soustraire la valeur d'entrée du résultat.
- `Multiplication (fois)` : Implémentez cette fonction pour multiplier le résultat par la valeur d'entrée.
- `Division (divide)` : Implémentez cette fonction pour diviser le résultat par la valeur d'entrée. Assurez-vous de gérer la division par zéro en affichant une alerte.
- `Réinitialiser l'entrée (resetInput)` : Cette fonction réinitialisera le champ de saisie lorsque l'utilisateur cliquera sur le bouton de réinitialisation.
- `Réinitialiser le résultat (resetResult)` : Cette fonction réinitialisera le résultat affiché à 0.

**Étape 3**

- En haut de l'environnement de laboratoire, repérez le menu Terminal. Cliquez dessus pour ouvrir une liste déroulante, puis sélectionnez « Nouveau Terminal ». Utilisez la commande « npm start » pour démarrer le serveur de développement.
- Assurez-vous d'avoir installé les dépendances nécessaires (comme React, ReactDOM et les scripts React).
- Vous pouvez maintenant visualiser l'application dans votre navigateur en accédant à localhost:3000. Pour afficher le résultat, cliquez sur l'icône Aperçu du navigateur située dans le panneau de gauche. Il s'agit de la dernière icône du panneau.
- Dans votre navigateur, saisissez : http://localhost:3000 pour afficher le résultat. Une application de calculatrice simple et fonctionnelle.