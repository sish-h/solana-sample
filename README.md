# solana-sample
A sample TypeScript project for interacting with the Solana blockchain.

## What it does
This project provides a basic example of how to create and manage a Solana program using TypeScript. It includes a simple contract that allows you to store and retrieve data from the blockchain.

## Installation
To get started, clone this repo and install the dependencies:
```bash
git clone https://github.com/your-username/solana-sample.git
cd solana-sample
npm install
```
## Running the project
To build and deploy the contract, run:
```bash
npm run build
npm run deploy
```
You can then use the `npm run test` script to test the contract's functionality.

## Example usage
Here's a quick example of how to use the contract:
```typescript
import { establishConnection, storeData, retrieveData } from './contract';

// Establish a connection to the Solana cluster
const connection = establishConnection();

// Store some data on the blockchain
storeData(connection, 'Hello, world!');

// Retrieve the stored data
const data = retrieveData(connection);
console.log(data);
```
Check out the `contract.ts` file for more information on how to use the contract's functions.