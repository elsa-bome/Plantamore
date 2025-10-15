## Getting Started

How to set up the project on your local machine <br>

### Prerequisites

- Git - [Download & Install Git](https://git-scm.com/downloads) :link:

- Node.js - [Download & Install Node.js](https://nodejs.org/en/download/) :link: <br>
  After downloading & installing Node.js, open a cmd terminal and install the following command.
  - npm

```sh
  npm install -g npm
```

- Pyhton - [Download & Install Python](https://www.python.org/downloads/) :link: <br>
  In the Python setup window check the **Add Python 3.10 to PATH** box

#### iOS operating system

- Xcode - [Download & Install Xcode](https://developer.apple.com/xcode/) :link:

1. Open **Xcode**
2. Go to **Xcode** --> **Preferences...**
3. Go to the **Locations** panel and make sure you have the latest Command Line Tools
4. Go to **Xcode** --> **Open Developer Tool** --> **Simulator**

#### Windows operating system

- Android Studio - [Download & Install](https://developer.android.com/studio) :link: <br>

1. Open **Android Studio**
2. Click on **Device Manager** in upper right corner.
3. Click on **Create device**
4. Choose device **Pixel 2**
5. Click **Next**
6. Download **R**
7. Click **Next** followed by **Finish**
8. Press the **Play, :arrow_forward:** button to start your device emulator.

### Installation :rocket:

1. Clone the repository

```sh
   git clone https://github.com/independent-project-sts/Acka.git
```

2. Install npm packages <br>

The following command have to be installed in .../Acka/nativefront>

```sh
   npm install
```

If the above step does not work, try following in .../Acka/nativefront>

```sh
   npm install --force
```

### Open two cmd terminals, one for the Backend :wrench: and one for the Frontend :art: before proceeding with the instructions. <br>

#### Backend :wrench:

The following commands have to be installed in where the pip files are located on your local machine. If you followed the installation instructions, the commands below will have to be installed in .../Acka> if not stated otherwise.

Install pipenv (only required for first time installation)

```sh
  pip install pipenv
```

Activate the virtual environment pipenv

```sh
  pipenv shell
```

Install Django (only required for first time installation)

```sh
  pipenv install django
```

Start the server (this command needs to be executed in .../Acka/backend>)

- For Windows operating system

```sh
  python manage.py runserver
```

- For iOS operating system

```sh
  python3 manage.py runserver
```

#### Frontend :art:

The following commands have to be installed in .../Acka/nativefront> <br>

Install expo

```sh
  npm i -g expo-cli
```

To start the simulator/emulator make sure to start Xcode or Android Studio, and start your installed device before you proceed with the next step. <br>

Start the server

```sh
  npm start
```

Follow the Metro Bundler instuctions to start simulator/emulator on you local machine. <br>

For iOS users: first time you run the project on your simulator you will get a **Open in "Expo"?** popup-window, with **Cancel** and **Open** options, click **Open**.

## Authors

@HannahLiljestam <br>
@kerstinwarja <br>
@motmarsda <br>
@PelleFre <br>
@Tjetjetjenare <br>
@whatmat <br>

## Acknowledgments

- [GitHub Emoji Cheat Sheet](https://www.webpagefx.com/tools/emoji-cheat-sheet) :link:
- [React Native Directory](https://reactnative.directory/) :link:
- [Ionicons Framework](https://ionic.io/ionicons) :link:
