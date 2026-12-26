<div align="center">
  <h1>UrbanHUB</h1>
  <p>
    <img src="https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB" alt="React" height="22">
    <img src="https://img.shields.io/badge/TypeScript-007ACC?logo=typescript&logoColor=white" alt="TypeScript" height="22">
    <img src="https://img.shields.io/badge/Ant%20Design-1890FF?logo=antdesign&logoColor=white" alt="Ant Design" height="22">
    <img src="https://img.shields.io/badge/Firebase-ffca28?logo=firebase&logoColor=black" alt="Firebase" height="22">
  </p>
</div>

UrbanHUB is a high-fidelity web app prototype for planning city trips with AI assistance. It suggests routes, attractions and transport options based on your preferences.

The AI is simulated: the prototype shows how an assistant could fit into trip planning, without calling a real model.

## Screenshots

| My trips | |
|---|---|
| ![My trips, first view](images/Home-1.png) | ![My trips, second view](images/Home-2.png) |

| Create a trip | |
|---|---|
| ![Create a trip, step 1](images/Create-1.png) | ![Create a trip, step 2](images/Create-2.png) |
| ![Create a trip, step 3](images/Create-3.png) | ![Create a trip, step 4](images/Create-4.png) |

| Trip overview | |
|---|---|
| ![Trip overview, first view](images/Overview-1.png) | ![Trip overview, second view](images/Overview-2.png) |

## Run it

You need [Node.js](https://nodejs.org/), a Google Maps API key and an [Unsplash](https://unsplash.com/developers) access key (for attraction photos).

```bash
git clone https://github.com/lithekevin/urbanhub.git
cd urbanhub
npm install
cp .env.example .env    # then put your two keys in .env
npm start
```

The app opens on <http://localhost:3000>.

## Contributors

- [Alessandro Bianco](https://github.com/alewhite11)
- [Elia Ferraro](https://github.com/EliaFerraro)
- [Sylvie Molinatto](https://github.com/Sylvie-Molinatto)
- [Kevin Gjeka](https://github.com/lithekevin)
