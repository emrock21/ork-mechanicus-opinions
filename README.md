# Ork Mechanicus Opinions Log

An on-chain ledger of how Orks feel about fighting different forces of the Adeptus Mechanicus.  
Each entry records the Forge World or cohort encountered, the Ork reaction, the reason behind it,  
and the outcome of the scrap. The community votes whether each opinion is  
**WAAAGH-approved** or **not proppa'.**

---

## Contract

Deployed on Base:  
`0x5decb437062011a0e82b3cc9dd15159bd6807c6c`  
https://basescan.org/address/0x5decb437062011a0e82b3cc9dd15159bd6807c6c#code

Main file: `contracts/OrkMechanicusOpinions.sol`

---

## How it works

Each entry stores:

- `forgeWorld` – Forge World, Skitarii cohort, Tech-Priest order, etc.  
- `reaction` – How the Orks feel about fighting them  
- `reason` – Why the Orks think that  
- `outcome` – What happened in the fight  
- `remark` – Extra Orky comment  
- `approved` / `rejected` – Community votes  

Entry **0** is a built-in example.

---

## Example Entry

```solidity
recordOpinion(
  "Forge World Ryza",
  "DESE ORANGE TECH-HUMIES MAKE BIG BOOMZ, WE LIKE DAT!",
  "Dey bring lots o' plasma gunz an' explode real nice when ya hit 'em.",
  "Da scrap was loud, flashy, an' full o' burny dakka everywhere.",
  "Orks say: 'If it goes KABOOM, itz proppa!'"
);


Voting
voteOpinion(1, true);   // WAAAGH-approved
voteOpinion(1, false);  // Not proppa'


Closing Note
A roaring, messy chronicle of Orky judgments —
which Forge Worlds are worth a proppa’ fight, and which are just quiet tin gitz wiv no boom.
