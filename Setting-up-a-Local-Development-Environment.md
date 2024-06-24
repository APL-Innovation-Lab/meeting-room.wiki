These are instructions for getting started on a Mac/unix machine. Windows instructions TBD.

### Dependencies

Install these dependencies if you don't already have them:

-   [git](https://formulae.brew.sh/formula/git)
-   [nvm](https://formulae.brew.sh/formula/nvm)

### Download

Clone the source code with the HTTP:

```sh
git clone https://github.com/APL-Innovation-Lab/meeting-room-prototype
```

or with SSH:

```sh
git clone git@github.com:APL-Innovation-Lab/meeting-room-prototype
```

### Configuration

`install` (if necessary) and `use` with nvm:

```sh
cd meeting-room-prototype
nvm install # if necessary
nvm use
```

Install NPM dependencies:

```sh
npm install
```

And run the dev server:

```sh
npm run dev
```
