# Objective

* Build a hosted, single page application which allows a user to enter chess moves in the FEN format and watch the game be played in on a chess board with play/pause/stop type controls to move back and forth through the move list.
* Put in practice our HTML/CSS/Javascript skills to build out the UI and UX experience in the application.
* Build out a CI/CD pipeline using Github Actions that will run our unit tests and deploy our application to AWS.

# Learning Objectives

Goals
--
* Be able to design layout and content using HTML/CSS
* Use templates and Javascript to dynamically build out content for the application
* Use media queries to change styling to make our application mobile-friendly
* Use best practices around accessibility for our application
* Provide dynamic interactions in the application using Javascript
* Leverage Github Actions to provide a CI/CD pipeline for the application
* Use Jest to build out unit tests to be run in our CI/CD pipeline
* Use AWS CloudFormation to deploy the application to a public S3 bucket in our CI/CD pipeline

# Milestones
1. Build out the mobile-friendly header and layout of the application with instructions and user input controls as well as a chess board visualization and play/pause/stop controls using HTML and CSS
2. Provide the ability to input chess moves in FEN format, re-order them, validate the input, and provide bulk copy/paste ability. This will include writing unit tests with Jest to test our Javascript code.
3. Animate the chess board to layout the pieces based on iterating over the chess moves and provide the user controls such as fast-forward, rewind, pause, and play.
4. Build a CI/CD pipeline using Github Actions to be triggered on Pull Requests that run the unit tests
5. Enhance the CI/CD pipeline using AWS CloudFormation to build out a publicly website hosted in AWS via S3

# Requirements

<table>
  <thead>
    <tr>
      <th>Requirement</th>
      <th>Issue(s)</th>
      <th>Notes</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td colspan="3"><a href="https://github.com/Svjard/chessplayback/milestone/1">Milestone 1 - Layout and Styling</a></td>
    </tr>
    <tr>
      <td>Header
        <ul>
          <li>Chess logo</li>
          <li>Application name</li>
        </ul>
      </td>
      <td>
        <ul>
          <li><a href="https://github.com/Svjard/chessplayback/issues/1">Header - Logo and App Name</a></li>
        </ul>
      </td>
      <td>
        <i>You can use any color scheme you choose for the header.</i>
      </td>
    </tr>
    <tr>
      <td>Container</td>
      <td>
        <ul>
          <li><a href="https://github.com/Svjard/chessplayback/issues/2">Container - Split View with Responsive Design</a></li>
        </ul>
      </td>
      <td><i>Recommend focusing on using Flexbox for layout everywhere</i></td>
    </tr>
    <tr>
      <td>Input Pane <ul><li>Instructions</li><li>Input List & Controls</li></ul></td>
      <td>
        <ul>
          <li><a href="https://github.com/Svjard/chessplayback/issues/3">User Instructions</a></li>
          <li><a href="https://github.com/Svjard/chessplayback/issues/4">User Input - Input List and Controls</a></li>
        </ul>
      </td>
      <td></td>
    </tr>
  </tbody>
</table>

# User Interaction and Design

## Milestone 1

[Web](https://drive.google.com/file/d/12Mztv-w0nCktudyDaCjZLo1bhgLCjsf-/view?usp=share_link)
[Mobile](https://drive.google.com/file/d/1T3IoHC9hHclJOcggTkekIkoN5xcM_vN-/view?usp=share_link)

## Milestone 2

[Web](https://drive.google.com/file/d/1XzCNrH148D1X8NIu16sJ2KxKInsL3QfJ/view?usp=share_link)
[Mobile](https://drive.google.com/file/d/1nBepiZa7g66Y89mXrIl-y60N3IYrJ3-O/view?usp=share_link)

## Milestone 3

[Interactions](https://drive.google.com/file/d/10AY4eOg4uBtQdbzpn2wzj3ZBMurQXY6v/view?usp=share_link)

## Full Demo

[Demo](https://drive.google.com/file/d/1kc2sLP1tzvLRlicZorIsC__k5sjvPonp/view?usp=share_link)