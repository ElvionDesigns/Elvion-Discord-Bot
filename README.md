# Elvion Designs Discord Bot

Discord-only store and commission bot built with Discord.js v14 and MongoDB.

## Included so far
- Slash commands for browsing and adding products
- Commission request creation and private order channels
- Commissioner claiming and order status updates
- Royalty points ledger (10 points per R$1) with unique reference protection
- Discount code creation and validation
- Basic order and revenue analytics

## Setup
1. Use Node.js 20 or newer.
2. Copy `.env.example` to `.env` and fill in the values.
3. Run `npm install`.
4. Run `npm run deploy` once to register slash commands.
5. Run `npm start`.

Set `DISCORD_TOKEN`, `CLIENT_ID`, `MONGODB_URI`, and (for a server-specific deployment) `GUILD_ID`. Set `COMMISSIONS_CATEGORY_ID` to create private commission channels. Never commit `.env` or share your bot token.

## Payment verification
This starter does not claim to verify Roblox purchases automatically. Staff must confirm payments using a trusted source before recording royalty or delivering paid products. The royalty command records a staff-entered amount and a unique reference; it awards points at 10 points per Robux.

## Important
This is the first working foundation, not the complete feature list yet. DM modmail, full two-way support relay, customer reviews/profiles, redemption of points for rewards, purchase notifications, full reporting, and automated delivery still need to be added and tested.

## Roblox verification and join roles
- Set `AUTO_ROLE_ID` to the role new members receive when they join.
- Set `MEMBER_ROLE_ID` to the role awarded after Roblox ownership verification. The auto role is removed after successful verification.
- Set `GUILD_ID` to your Discord server ID.
- Enable **Server Members Intent** in Discord Developer Portal → Bot → Privileged Gateway Intents. This is required for join-role automation.
- Run `/verify-panel` to post the verification panel, or members can use `/verify`.
- Verification checks a temporary code in the public Roblox profile description. Users never need to share their password.
