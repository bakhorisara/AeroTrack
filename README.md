# AeroTrack — Airplane Spare Parts Provenance on Ethereum

A Solidity smart contract that secures the traceability of airplane spare parts
on the Ethereum blockchain. Developed as part of the Industrial Blockchain
Laboratory (Software Engineering & Digitalization, ENSEM — Hassan II University
of Casablanca).

## Objective
Replace falsifiable paper certificates (EASA Form 1, FAA 8130-3) with an
immutable and decentralized registry. Each part is tracked from manufacturing
to maintenance, with access control ensuring that only authorized entities
can perform actions.

## Features
- **Part registration** by the manufacturer (`manufacturePart`)
- **Secure ownership transfer** (`transferPart`)
- **Traceable maintenance logging** (`logMaintenance`)
- **Role-Based Access Control (RBAC)** via Solidity modifiers
- **Full traceability** through Ethereum events (gas-efficient)

## Tech Stack
- Solidity `^0.8.19`
- Remix IDE (Remix VM for testing)

## Architecture
- `enum PartStatus` : Manufactured, InTransit, Installed, Retired
- `struct Part` : serial number, name, manufacturer, current owner, status, `exists` flag
- `mapping(uint256 => Part)` : maps a serial number to its part
- Modifiers : `onlyAuthority`, `partExists`, `onlyPartOwner`

## Deployment & Testing (Remix IDE)
1. Open [Remix IDE](https://remix.ethereum.org/) and create `AeroTrack.sol`.
2. Paste the code and compile with version `0.8.19`.
3. Go to *Deploy & Run* tab → select **Remix VM** → click **Deploy**.
4. Simulate the supply chain with multiple accounts :
   - Account 1 (Manufacturer) : `manufacturePart(999, "Boeing 737 Landing Gear")`
   - Account 3 (Hacker) : attempt `transferPart` → expected failure ("Not the owner.")
   - Account 1 → Account 2 : legitimate `transferPart` → success
   - Account 2 (Airline) : `logMaintenance` → success

## Author
Sara BAKHORI — ENSEM, Hassan II University of Casablanca  
Supervisor : Khalid BOKHDIR — Academic Year 2024–2025
