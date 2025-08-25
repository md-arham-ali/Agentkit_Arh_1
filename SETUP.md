# CDP Chatbot Setup Guide

## 🚀 Quick Start

1. **Install dependencies** (already done):
   ```bash
   npm install
   ```

2. **Create environment file**:
   Create a `.env` file in the root directory with your credentials.

3. **Run the chatbot**:
   ```bash
   npm run chatbot
   ```

## 📋 Required Environment Variables

Create a `.env` file with these variables:

```bash
# Required: OpenAI API Key
OPENAI_API_KEY=your_openai_api_key_here

# Required: CDP Credentials
CDP_API_KEY_ID=your_cdp_api_key_id_here
CDP_API_KEY_SECRET=your_cdp_api_key_secret_here
CDP_WALLET_SECRET=your_cdp_wallet_secret_here

# Optional: Network Settings
NETWORK_ID=base-sepolia
RPC_URL=your_rpc_url_here
PAYMASTER_URL=your_paymaster_url_here
IDEMPOTENCY_KEY=your_idempotency_key_here
ADDRESS=0x...
```

## 🔧 How to Get CDP Credentials

1. Visit [docs.cdp.coinbase.com](https://docs.cdp.coinbase.com)
2. Create a CDP account
3. Navigate to API Keys section
4. Generate new API key and secret
5. Create a wallet and get the wallet secret

## 🎯 Available Modes

- **Chat Mode**: Interactive conversation
- **Autonomous Mode**: Agent runs independently

## 📁 Project Structure

```
Agentkit_Arh/
├── bot.ts              # Main chatbot application
├── package.json         # Dependencies and scripts
├── tsconfig.json       # TypeScript configuration
├── .env                # Environment variables (create this)
└── README.md           # Detailed documentation
```

## 🐛 Troubleshooting

- **Import errors**: Dependencies are already installed
- **Environment errors**: Check your `.env` file
- **CDP errors**: Verify your API credentials
- **Network errors**: Check your RPC URL and network ID

## ✅ Verification

The setup has been tested and verified to work with:
- ✅ All required imports
- ✅ Dependencies installed
- ✅ TypeScript configuration
- ✅ Scripts configured

## 🚀 Ready to Run!

Once you create your `.env` file with the required credentials, you can start the chatbot with:

```bash
npm run chatbot
```
