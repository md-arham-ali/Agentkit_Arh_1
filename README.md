# AgentKit ARH - CDP Chatbot

A chatbot application built with Coinbase Developer Platform (CDP) AgentKit that can interact with blockchain networks.

## Features

- **Interactive Chat Mode**: Chat with the agent to perform blockchain operations
- **Autonomous Mode**: Agent runs independently and performs creative blockchain actions
- **Multi-Network Support**: Works with EVM and Solana networks
- **Smart Wallet Integration**: Uses CDP smart wallets for secure transactions
- **Action Providers**: Supports various blockchain actions like ERC-20, ERC-721, WETH operations

## Prerequisites

- Node.js 18+ 
- npm or yarn
- OpenAI API key
- Coinbase Developer Platform (CDP) account and API credentials

## Installation

1. Clone the repository
2. Install dependencies:
   ```bash
   npm install
   ```

## Environment Setup

Create a `.env` file in the root directory with the following variables:

```bash
# Required: OpenAI API Key for the LLM
OPENAI_API_KEY=your_openai_api_key_here

# Required: Coinbase Developer Platform (CDP) credentials
CDP_API_KEY_ID=your_cdp_api_key_id_here
CDP_API_KEY_SECRET=your_cdp_api_key_secret_here
CDP_WALLET_SECRET=your_cdp_wallet_secret_here

# Optional: Network configuration (defaults to base-sepolia)
NETWORK_ID=base-sepolia
RPC_URL=your_rpc_url_here

# Optional: Paymaster for sponsored transactions
PAYMASTER_URL=your_paymaster_url_here

# Optional: Idempotency key for transactions
IDEMPOTENCY_KEY=your_idempotency_key_here

# Optional: Specific wallet address
ADDRESS=0x...
```

## Usage

### Run the Chatbot

```bash
npm run chatbot
```

### Available Modes

1. **Chat Mode**: Interactive conversation with the agent
   - Type your questions or requests
   - Type 'exit' to quit

2. **Autonomous Mode**: Agent runs independently
   - Performs creative blockchain actions
   - Runs at specified intervals

## Project Structure

- `bot.ts` - Main chatbot application
- `package.json` - Dependencies and scripts
- `tsconfig.json` - TypeScript configuration
- `.env` - Environment variables (create this file)

## Dependencies

- `@coinbase/agentkit` - CDP AgentKit for blockchain interactions
- `@coinbase/agentkit-langchain` - LangChain integration
- `@langchain/*` - LangChain framework for AI agents
- `dotenv` - Environment variable management
- `ts-node` - TypeScript execution

## Getting Started with CDP

1. Visit [docs.cdp.coinbase.com](https://docs.cdp.coinbase.com)
2. Create a CDP account
3. Generate API keys and wallet secrets
4. Configure your network settings

## Troubleshooting

- Ensure all required environment variables are set
- Check your CDP API credentials
- Verify network connectivity
- Check OpenAI API key validity

## License

Private - See package.json for details
