defi-sentinel/
├─ package.json
├─ next.config.js
├─ pages/
│ └─ index.tsx
├─ lib/
│ └─ provider.ts
├─ components/
│ └─ PriceChart.tsx
├─ README.md{
"name": "defi-sentinel",
"version": "0.1.0",
"private": true,
"scripts": {
"dev": "next dev -p 3000",
"build": "next build",
"start": "next start"
},
"dependencies": {
"next": "13",
"react": "18",
"react-dom": "18",
"ethers": "^6.0.0",
"swr": "^2.0.0",
"chart.js": "^4.0.0",
"react-chartjs-2": "^5.0.0"
}
}import { ethers } from "ethers";


// Simple provider factory (Infura/Alchemy env variables expected)
export function makeProvider(): ethers.BrowserProvider {
const url = process.env.RPC_URL || "https://mainnet.infura.io/v3/" + (process.env.INFURA_KEY || "");
const provider = new ethers.BrowserProvider(new ethers.JsonRpcProvider(url));
return provider;
}import useSWR from 'swr';
import Head from 'next/head';
import dynamic from 'next/dynamic';
const PriceChart = dynamic(() => import('../components/PriceChart'), { ssr: false });
import { makeProvider } from '../lib/provider';


async function fetchPrice() {
try {
const provider = makeProvider();
// example: get ETH price from Uniswap V3 pool or from chainlink feed
// here we just get latest block number to show on UI
const b = await provider.getBlockNumber();
return { block: b };
} catch (e) {
return { error: String(e) };
}
}


export default function Home() {
const { data, error } = useSWR('price', fetchPrice, { refreshInterval: 5000 });


return (
<div className="p-6">
<Head>
<title>DeFi-Sentinel</title>
</Head>
<h1 className="text-3xl font-bold mb-4">DeFi-Sentinel</h1>
<p className="mb-4">Monitoring demo — latest block: {data?.block ?? 'loading...'}</p>
<PriceChart />
{error && <pre className="text-red-600">{String(error)}</pre>}
</div>
);
}import { Line } from 'react-chartjs-2';
import { useState, useEffect } from 'react';


export default function PriceChart() {
const [labels, setLabels] = useState<string[]>([]);
const [values, setValues] = useState<number[]>([]);


useEffect(() => {
const id = setInterval(() => {
setLabels(l => [...l.slice(-50), new Date().toLocaleTimeString()]);
setValues(v => [...v.slice(-50), Math.random() * 2000]);
}, 1500);
return () => clearInterval(id);
}, []);


const data = {
labels,
datasets: [
{
label: 'Mock price',
data: values,
tension: 0.2,
},
],
};


return <div style={{height:300}}><Line data={data} /></div>;
}DeFi-Sentinel
=============
Demo dashboard pour surveiller chain events & prices.


Env:
- set RPC_URL or INFURA_KEY


Run:
npm install
npm run dev
