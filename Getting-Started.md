Requirements are needed to install this nodes palette.

## Requirements

Please ensure your system meets the following requirements:
- Node.js Version >= 18
- Node-RED Version >= 3

Enter the following command to know the version of Node.js:

```bash
node -v
```

If you need to upgrade Node.js, go to their [site](https://nodejs.org/en/download).

## Installing

You can install this module in the following ways:

### Manage Palette

Open your browser and enter `localhost:1880`.
Click on the menu then select `Manage palette`.

![manage-palette](https://github.com/GogoVega/node-red-contrib-cloud-firestore/blob/master/assets/wiki/images/manage-palette.png)

Click on the `Install` tab then hit `@gogovega/node-red-contrib-cloud-firestore` and finally click on `Install`.

![install-from-palette](https://github.com/GogoVega/node-red-contrib-cloud-firestore/blob/master/assets/wiki/images/install-from-palette.png)

> [!WARNING]
> After installation, a restart of Node-RED is required in order to load the Config Node. This is a current limitation of Node-RED.

### Command Line

1. Open your terminal and paste the following command:

```bash
cd ~/.node-red
npm install @gogovega/node-red-contrib-cloud-firestore --omit=dev
```
2. Restart Node-RED.

## Next Step

- [[Build a Cloud Firestore database|Build-Database]]
- [[Configure the Config Node|Config-Node]]