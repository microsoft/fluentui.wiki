## Updates coming!

We're currently working on updates to our getting started tutorials. In the meantime, we recommend going through [this frontend bootcamp material](https://github.com/Microsoft/frontend-bootcamp) (starting with "Day two" if you're already familiar with React and other web technologies) instead of the tutorial below. The bootcamp material was written by Fabric team members and is much more up to date with current best practices.

## Former tutorial content

:bangbang: **This content may be out of date. We recommend following the [frontend-bootcamp](https://github.com/Microsoft/frontend-bootcamp) tutorials instead.** :bangbang:

### Overview
In this tutorial, let's build a simple React app with an Office UI Fabric React DocumentCard.

### Prerequisites

#### Node.js and npm

- Install **Node.js LTS 8** (v.8.11.x as of writing) from the **[Node.js website](https://nodejs.org/en/)**.
- Install **[Git](https://git-scm.com/)**.
- For code editing we like **[Visual Studio Code ](https://code.visualstudio.com/)**

>You can check your node and npm version by running `node -v` and `npm -v` respectively.


#### create-react-app package

We will use [Create React App](https://facebook.github.io/react/blog/2016/07/22/create-apps-with-no-configuration.html) to quickly create a React app for this tutorial.

Once node and npm is installed, type the following command in a console to install the `create-React-app` npm package.

```
npm install -g create-react-app
```

#### Visual Studio Code
Download and install [Visual Studio Code](https://code.visualstudio.com/).

>We will use Visual Studio Code as our code editor for this tutorial. Feel free to use your favorite code editor of choice if you do not want to use Visual Studio Code.

### Step 1: Create react app
In a console, type the following command to create a simple React app.

```
create-react-app documentcardbasic-demo
```

This will install the required depedencies and scaffold a simple React app.

![create-react-app command completed](./images/create-react-app-created.png)

Once its complete, navigate to the `documentcardbasic-demo` folder.

```
cd documentcardbasic-demo
```

Type the following command to launch the React app in your browser.

```
npm start
```

![create-react-app preview in browser](./images/create-react-app-preview.png)

### Step 2: Install office-ui-fabric-react package
To use Fabric React in your project, you will need to first install the `office-ui-fabric-react` npm package. Type the following in the console to install the package:

```
npm install office-ui-fabric-react --save
```

>If you have `npm start` command still running, terminate the command by pressing `Ctrl+C`.

### Step 3: Install All Dependencies
All dependencies of the sample project need to be installed before the project can be launched. To install all dependencies, type the following:

```
npm install
```

### Step 4: Add DocumentCardBasic component
Open the `documentcardbasic-demo` project folder in Visual Studio Code.

Open the file `src\App.js` and replace the existing code inside `render` method to only return the `DocumentCard` component:

```jsx
<DocumentCard onClickHref='http://bing.com'>
  <DocumentCardPreview
    previewImages={ [
      {
        previewImageSrc: require('./documentpreview.png'),
        iconSrc: require('./iconppt.png'),
        width: 318,
        height: 196,
        accentColor: '#ce4b1f'
      }
    ] }
  />
  <DocumentCardTitle title='Revenue stream proposal fiscal year 2016 version02.pptx'/>
  <DocumentCardActivity
    activity='Created Feb 23, 2016'
    people={
      [
        { name: 'Kat Larrson', profileImageSrc: require('./avatarkat.png') }
      ]
    }
    />
</DocumentCard>
```

`DocumentCard` component contains the `DocumentCardPreview`, `DocumentCardTitle` and `DocumentCardActivity` components that help you describe the document card.

Since `office-ui-fabric-react` is a npm module, we will need to import the document card component in the `App` component.

Add the following import statement at the top of the `src\App.js` file just below `import './App.css'`:

```js
import {
  DocumentCard,
  DocumentCardPreview,
  DocumentCardTitle,
  DocumentCardActivity
} from 'office-ui-fabric-react/lib/DocumentCard';
```

Notice how we import only the specific component module from `lib` folder instead of importing the entire `office-ui-fabric-react` module.

Save the `src\App.js` file.

Below is an example of how you can similarly import other components:

```js
import { DefaultButton, PrimaryButton } from 'office-ui-fabric-react/lib/Button';
```

Open `index.html` file.

Fabric React components provide support for Left-to-Right (LTR) and Right-to-Left (RTL) rendering out of the box.

You can specify the default direction in your `index.html`. Add the `dir` attribute with the value `ltr` to the `<html>` element:

```html
<html lang="en" dir="ltr">
```

Load Office UI Fabric styles by linking to the Office UI Fabric CDN. Add the following to the `<head`> element:

```html
<link rel="stylesheet" href="https://static2.sharepointonline.com/files/fabric/office-ui-fabric-core/9.6.1/css/fabric.min.css">
```

Save the file.

Copy the following images from GitHub to `src` folder.
* [avatarkat.png](./images/avatarkat.png)
* [iconppt.png](./images/iconppt.png)
* [documentpreview.png](./images/documentpreview.png)

## Step 5: Preview document card
Switch to the console and type the following to preview your app in the browser:

```
npm start
```

You should see the document card component in your app.

![DocumentCard preview](./images/react-app-doccard-preview.png)

### Next steps
Congratulations! You have successfully built a simple React app with an Office UI Fabric React DocumentCard.

As next steps, try using other components like `DetailsLists`, `Callout` etc.,


