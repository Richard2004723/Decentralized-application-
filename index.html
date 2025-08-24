import React, { useState, useEffect } from 'react';
// These imports are for the UI components.
import {
  Card,
  CardHeader,
  CardContent,
  CardTitle,
  CardDescription
} from '@/components/ui/card';
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';
import { Label } from '@/components/ui/label';
import {
  Wallet,
  Coins,
  ArrowUpCircle,
  CircleDashed,
  Download
} from 'lucide-react';
import {
  Popover,
  PopoverContent,
  PopoverTrigger,
} from '@/components/ui/popover';

// The main application component
const App = () => {
  // State variables for the dApp's data
  const [address, setAddress] = useState(null);
  const [balance, setBalance] = useState('0.00');
  const [totalSupply, setTotalSupply] = useState('0.00');
  const [mintAmount, setMintAmount] = useState('');
  const [airdropRecipient, setAirdropRecipient] = useState('');
  const [airdropAmount, setAirdropAmount] = useState('');
  const [isConnecting, setIsConnecting] = useState(false);
  const [isMinting, setIsMinting] = useState(false);
  const [isAirdropping, setIsAirdropping] = useState(false);
  const [statusMessage, setStatusMessage] = useState('');
  const [showStatus, setShowStatus] = useState(false);

  // A helper function to show temporary status messages
  const showTemporaryStatus = (message) => {
    setStatusMessage(message);
    setShowStatus(true);
    setTimeout(() => {
      setShowStatus(false);
      setStatusMessage('');
    }, 3000);
  };

  // Connects the user's wallet
  const connectWallet = async () => {
    setIsConnecting(true);
    try {
      // Check if a Web3 provider (like MetaMask) is available
      if (typeof window.ethereum !== 'undefined') {
        const accounts = await window.ethereum.request({ method: 'eth_requestAccounts' });
        if (accounts.length > 0) {
          setAddress(accounts[0]);
          showTemporaryStatus('Wallet connected successfully!');
          // Call functions to get token info
          fetchTokenData();
        }
      } else {
        showTemporaryStatus('Please install a Web3 wallet like MetaMask.');
      }
    } catch (error) {
      console.error('Error connecting wallet:', error);
      showTemporaryStatus('Failed to connect wallet.');
    } finally {
      setIsConnecting(false);
    }
  };

  // Fetches the token balance and total supply (simulated)
  const fetchTokenData = async () => {
    // In a real dApp, you would use ethers.js here to call your smart contract
    // For example:
    // const provider = new ethers.providers.Web3Provider(window.ethereum);
    // const contract = new ethers.Contract(contractAddress, contractABI, provider);
    // const balance = await contract.balanceOf(address);
    // const totalSupply = await contract.totalSupply();

    // For this portfolio piece, we'll use placeholder values
    const mockBalance = (Math.random() * 10000).toFixed(2);
    const mockTotalSupply = (Math.random() * 100000).toFixed(2);

    setBalance(mockBalance);
    setTotalSupply(mockTotalSupply);
  };

  // Simulates minting tokens
  const mintTokens = async () => {
    if (!address) {
      showTemporaryStatus('Please connect your wallet first.');
      return;
    }
    setIsMinting(true);
    showTemporaryStatus('Minting in progress...');
    try {
      // In a real dApp, you would call the contract's mint function here
      // const transaction = await contract.mint(mintAmount);
      // await transaction.wait();
      
      // Simulating a delay for the transaction
      await new Promise(resolve => setTimeout(resolve, 2000));

      showTemporaryStatus(`${mintAmount} NXT minted successfully!`);
      // Update the token data after a successful transaction
      fetchTokenData();
    } catch (error) {
      console.error('Minting failed:', error);
      showTemporaryStatus('Minting failed. Please try again.');
    } finally {
      setIsMinting(false);
    }
  };

  // Simulates airdropping tokens
  const airdropTokens = async () => {
    if (!address) {
      showTemporaryStatus('Please connect your wallet first.');
      return;
    }
    setIsAirdropping(true);
    showTemporaryStatus('Airdrop in progress...');
    try {
      // In a real dApp, you would call the contract's airdrop function here
      // const transaction = await contract.airdrop(airdropRecipient, airdropAmount);
      // await transaction.wait();

      // Simulating a delay for the transaction
      await new Promise(resolve => setTimeout(resolve, 2000));

      showTemporaryStatus(`Airdrop of ${airdropAmount} NXT to ${airdropRecipient} successful!`);
      // Update the token data after a successful transaction
      fetchTokenData();
    } catch (error) {
      console.error('Airdrop failed:', error);
      showTemporaryStatus('Airdrop failed. Please try again.');
    } finally {
      setIsAirdropping(false);
    }
  };

  // UseEffect to fetch data on initial load and wallet change
  useEffect(() => {
    if (address) {
      fetchTokenData();
    }
  }, [address]);

  return (
    <div className="min-h-screen bg-gray-950 text-white flex flex-col items-center justify-center p-4 sm:p-8">
      <div className="w-full max-w-2xl text-center mb-8">
        <h1 className="text-4xl md:text-5xl font-bold text-transparent bg-clip-text bg-gradient-to-r from-blue-400 to-cyan-400">
          Nextolito dApp
        </h1>
        <p className="mt-2 text-lg text-gray-400">Interact with the Nextolito Token Smart Contract</p>
      </div>

      {/* Status Message Popover */}
      {showStatus && (
        <Popover open={showStatus}>
          <PopoverTrigger asChild>
            <div className="fixed top-4 right-4 z-50">
              <Button variant="outline" className="opacity-0"></Button>
            </div>
          </PopoverTrigger>
          <PopoverContent className="w-80 bg-gray-800 text-white border-gray-700">
            <div className="flex items-center space-x-2">
              <CircleDashed className="h-4 w-4 text-cyan-400 animate-spin" />
              <p className="text-sm font-medium">{statusMessage}</p>
            </div>
          </PopoverContent>
        </Popover>
      )}

      {/* Wallet Connection Status Card */}
      <Card className="w-full max-w-lg bg-gray-900 border border-blue-400 shadow-lg mb-6">
        <CardHeader>
          <CardTitle className="text-xl flex items-center gap-2 text-blue-300">
            <Wallet size={20} /> Wallet Status
          </CardTitle>
          <CardDescription className="text-gray-400">
            {address ? (
              `Connected: ${address.slice(0, 6)}...${address.slice(-4)}`
            ) : (
              'Not connected.'
            )}
          </CardDescription>
        </CardHeader>
        <CardContent>
          <Button
            onClick={connectWallet}
            disabled={isConnecting || !!address}
            className="w-full bg-blue-500 hover:bg-blue-600 transition-colors duration-300 text-white"
          >
            {isConnecting ? 'Connecting...' : address ? 'Wallet Connected' : 'Connect Wallet'}
          </Button>
        </CardContent>
      </Card>

      {/* Token Info Card */}
      <Card className="w-full max-w-lg bg-gray-900 border border-cyan-400 shadow-lg mb-6">
        <CardHeader>
          <CardTitle className="text-xl flex items-center gap-2 text-cyan-300">
            <Coins size={20} /> Nextolito Token Info
          </CardTitle>
          <CardDescription className="text-gray-400">Current token statistics on the network.</CardDescription>
        </CardHeader>
        <CardContent>
          <div className="grid grid-cols-2 gap-4">
            <div>
              <Label className="text-gray-500">Your Balance</Label>
              <p className="text-2xl font-bold text-white mt-1">{balance} NXT</p>
            </div>
            <div>
              <Label className="text-gray-500">Total Supply</Label>
              <p className="text-2xl font-bold text-white mt-1">{totalSupply} NXT</p>
            </div>
          </div>
        </CardContent>
      </Card>

      {/* Mint and Airdrop Actions */}
      <div className="w-full max-w-lg grid grid-cols-1 md:grid-cols-2 gap-6">
        {/* Mint Card */}
        <Card className="bg-gray-900 border border-purple-400 shadow-lg">
          <CardHeader>
            <CardTitle className="text-xl flex items-center gap-2 text-purple-300">
              <Download size={20} /> Mint NXT
            </CardTitle>
            <CardDescription className="text-gray-400">
              Mint new Nextolito tokens to your connected wallet.
            </CardDescription>
          </CardHeader>
          <CardContent>
            <form onSubmit={(e) => { e.preventDefault(); mintTokens(); }}>
              <Label htmlFor="mint-amount" className="text-gray-500">Amount</Label>
              <Input
                id="mint-amount"
                type="number"
                placeholder="100"
                value={mintAmount}
                onChange={(e) => setMintAmount(e.target.value)}
                className="mt-2 bg-gray-800 border-gray-700 text-white"
                required
              />
              <Button
                type="submit"
                disabled={isMinting || !address}
                className="w-full bg-purple-500 hover:bg-purple-600 transition-colors duration-300 mt-4 text-white"
              >
                {isMinting ? 'Minting...' : 'Mint Tokens'}
              </Button>
            </form>
          </CardContent>
        </Card>

        {/* Airdrop Card */}
        <Card className="bg-gray-900 border border-rose-400 shadow-lg">
          <CardHeader>
            <CardTitle className="text-xl flex items-center gap-2 text-rose-300">
              <ArrowUpCircle size={20} /> Airdrop NXT
            </CardTitle>
            <CardDescription className="text-gray-400">
              Send a batch of tokens to another address.
            </CardDescription>
          </CardHeader>
          <CardContent>
            <form onSubmit={(e) => { e.preventDefault(); airdropTokens(); }}>
              <div className="space-y-4">
                <div className="grid w-full items-center gap-1.5">
                  <Label htmlFor="airdrop-recipient" className="text-gray-500">Recipient Address</Label>
                  <Input
                    id="airdrop-recipient"
                    type="text"
                    placeholder="0x..."
                    value={airdropRecipient}
                    onChange={(e) => setAirdropRecipient(e.target.value)}
                    className="bg-gray-800 border-gray-700 text-white"
                    required
                  />
                </div>
                <div className="grid w-full items-center gap-1.5">
                  <Label htmlFor="airdrop-amount" className="text-gray-500">Amount</Label>
                  <Input
                    id="airdrop-amount"
                    type="number"
                    placeholder="50"
                    value={airdropAmount}
                    onChange={(e) => setAirdropAmount(e.target.value)}
                    className="bg-gray-800 border-gray-700 text-white"
                    required
                  />
                </div>
              </div>
              <Button
                type="submit"
                disabled={isAirdropping || !address}
                className="w-full bg-rose-500 hover:bg-rose-600 transition-colors duration-300 mt-4 text-white"
              >
                {isAirdropping ? 'Airdropping...' : 'Airdrop Tokens'}
              </Button>
            </form>
          </CardContent>
        </Card>
      </div>
    </div>
  );
};

export default App;
