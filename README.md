# To Do App 

**Author:** Katriina Chindjapin

## Project plan

### Project idea

An application for tracking tasks that need to be completed. Tasks are marked as finished once they are done. The app is suitable for a student who has a large number of course assignments.

For this 2.0 version I have added new styles using TailwindCSS, added a background with Vanta.js and some animations using Animate.css. The functionality is the same as in Project 1, and I have fixed all the previously known issues.

### Planned features

- Feature 1: Add tasks.
- Feature 2: Remove tasks.
- Feature 3: Mark tasks as complete.
- Feature 4: Filter tasks using the "Completed" and "In Progress" buttons.

### Wireframe / sketch

![Wireframe](img/todoapp.png)

## Web links

- **Published application:** [Link to Github Pages](https://katriinac.github.io/Project_3_ToDo/)
- **GitHub repository:** [Link to Github](https://github.com/katriinac/Project_3_ToDo)
- **Project video presentation:** [Link to the video](https://www.youtube.com/watch?v=uZvdK0tg44k)

## About the application

**[To Do]** is a web application where you can add tasks you wish to complete. Once tasks are finished, you can mark them as done. You can view completed or incomplete tasks using buttons, and tasks can be deleted if necessary. The application saves data automatically, meaning your information remains preserved even when you refresh the page.

## Technologies

- HTML – page structure.
- CSS – styling and layout.
- JavaScript – functionality, DOM scripting and form validation.
- LocalStorage – saving data in the browser.
- JavaScript libraries.

## How to use the application

1. Open the published application via the link above.
2. Fill in the form field.
3. Add an item and mark it as complete.
4. Add another item.
5. Check the visibility of the items using the "Active" or "Completed" buttons.
6. Click the "All" button.
7. Delete the completed items.
8. Refresh the page and verify whether the data persists in the browser.

## Running the application locally

1. Clone or download this repository to your computer.
2. Open the project folder in VS code.
3. Open the terminal in VS code.
4. Install the dependencies by npm install.
5. Then start the server by npm run dev.
6. Open the URL displayed in the terminal.

## Screenshots

![Screenshot of the application](img/completed2.0.png)

## Known issues / limitations

The previous issues have been fixed in this verson.

I haven't come across any issues so far, but I believe that it's possible that there could still be some.

## Self-assessment and learning reflection

Reflect on your work and learning process.

- What did I succeed in?
    - I succeeded in improving the Project 1 application to use external libraries and I managed to fix the previous issues with filtering. 
- What was challenging?
    - Learning how to implement tailwind to my code, because I feel like there was a lot of options on customising, and I coun't find the right ones for my project.
- What would I improve if I had more time?
    - I would change the overall look of my application. Change the fonts and color scheme. 
- What did I learn about external libraries?
    - Theres a lot of different libraries that you can use to add features to your application. For example using Animate.css you can add animations to your project and it's quite simple.
- My self-assessed project grade: **8/10 points**

## Sources and acknowledgements

- [Get started with Tailwind CSS](https://tailwindcss.com/docs/installation/using-vite) Installation guide and the other guides (layout, interactivity and more).

- [Vanta.js Fog](https://www.vantajs.com/?effect=fog) I used the guide on the site to apply the fog background to my application. I selected the fitting colours using the colour picker on the site, which then provided the code to put into script.js.

- [Animate.css](https://animate.style/) I used this to look up effects for my application.

- AI tool used: ChatGPT-5
  - I used it for styling my webpage with the TailWindCSS. I asked the right ways of making the classes for buttons and inputs (Such as the delete button, how do I make it look nice with the x in the middle without using a picture like I previously did.). I tried to match them with my previous css style. This way I learned how to implement the classes and make them look nice.
  - I also used it for configuring the vite.config file to work on github pages.
  - I asked how do I make the vanta background to resize with the body and it provided the very end of my code resizeObserver function. It also guided me to add !important in the css.

## License

This project is licensed under the MIT License.
