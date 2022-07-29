The [tic tac toe game](https://jjalvarezl.github.io/ReactStudy/1-tic-tac-toe) has the intention to understand step by step hoy react behaves.
Here you can find a short rationale of changes around the code:
 
1. The initial code has multiple empty and non functional components to complete through it's tutorial.
2. The this.renderSquare(n) functions are passing an id of the square to being draw by using props.
3. Props have been replaced with state to draw an "X" inside each square. 
   The this.renderSquare function is now without any parameter.
4. The board rendering is now depending on the board dimension. 
   The "key" reserverd word must be filled inside the div of the row as well as the Square component for react standards.
   More information at https://stackoverflow.com/questions/28329382/understanding-unique-keys-for-array-children-in-react-js
5. We passed the square state to be inside the board component and not belonging each squate itself by duplicating it's state.