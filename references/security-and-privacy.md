# Security, continuity, blockchain and privacy

## Security objectives and defensive controls

**Deck 10, pp. 8–25 and 39.** The course refers to five security objectives as **ICAAN**. Start an answer by naming what could be lost. Then explain how a control addresses that loss.

| Objective | What needs protection | An example with a reason |
|---|---|---|
| Integrity | The record remains correct and changes can be detected. | Verify a downloaded file against a digest from a trusted source. |
| Confidentiality | Only authorised parties can read the information. | Encrypt account information in transit and restrict who can see it. |
| Availability | The service is usable when people need it. | A redundant service can take over if the primary one fails. |
| Authenticity | The user, service or message really is who or what it claims to be. | Verify the server’s certificate or verify a signature with the sender’s trusted public key. |
| Non-repudiation | There is evidence linking a party to an action or message. | Keep a verifiable digital signature and a trustworthy record of the transaction. |

A **denial of service** disrupts legitimate access. A distributed incident involves many sources. In a management answer, explain the effect on customers and name relevant protections, such as capacity planning, traffic filtering through the provider, rate limiting and a continuity plan. **Interception between two communicating parties (MITM)** threatens confidentiality and can threaten integrity or authenticity. Use authenticated, encrypted connections and verify the service identity. A **phishing** message imitates a trusted sender to induce a risky action. Recognise mismatched addresses, unexpected requests or pressure, and verify through a known channel. A lookalike domain makes checking the actual destination particularly important.

In the sample incident question, an infected device should be isolated from the network while the response team investigates and restores it. For a service flooded with traffic, protect availability by coordinating filtering with the provider and using the established failover or continuity plan. Identify which service must remain available and how users will be informed. These are defensive answers to the management scenarios.

## Encryption, hashes and authentication

**Deck 10, pp. 26–39.** Encryption turns readable data into ciphertext so an authorised recipient can recover it with the proper key. **Symmetric encryption** uses a shared secret for encryption and decryption. It suits large volumes of data but requires a safe way to agree or distribute the key. **Asymmetric cryptography** uses a related public and private key pair. A sender can encrypt for the recipient using the recipient’s public key in an appropriate encryption scheme. The recipient uses the corresponding private key. For a digital signature, the signer uses a private signing key and others verify with the signer’s public key.

A **hash** maps data of arbitrary length to a fixed-length digest. SHA-256 gives a 256-bit digest. Comparing a file with a trusted digest can reveal a change. If an untrusted party supplies both the file and its digest, a matching digest alone establishes no sender identity. A signed digest can bind the message to the holder of a signing key. Encryption, hashing and authentication therefore address different parts of a case.

Authentication can use something a person **knows** (password), **has** (security key or smartcard) or **is** (a biometric characteristic). Multi-factor authentication verifies independent factor types. A password and a second password share one factor type. A password plus a hardware security key uses two. For a case in which a password has been exposed, add an independent factor and control the compromised credential. For repeated login guessing, throttling attempts and monitoring failures protect the authentication service.

## Downtime, disaster recovery and business continuity

**Deck 10, pp. 40–47. Downtime-management supplement, pp. 2–7.** Downtime interrupts operations, slows service and can damage trust. A business impact analysis identifies the services people depend on and sets restoration priorities. Fault tolerance can switch to backup components when hardware fails. High-availability design uses redundant systems and a tested way to switch over. Tested backups and recovery procedures help when data or a service must be restored.

| Management question | Worked railway example |
|---|---|
| What essential service must continue? | In a rush-hour ticketing outage, operations staff need safe passenger handling, clear announcements and a temporary way to manage access. This is **business continuity**. |
| How do we recover the technology? | The IT team restores the ticketing application and verified transaction data, tests them and reconciles manual records. This is **disaster recovery**. |
| How do we decide what comes first? | Assess effects on passenger safety, station operations, revenue and dependencies. Give the most time-critical service a restoration priority. |
| How do we know the plan works? | Exercise the fallback, time the restoration, check data completeness and revise responsibilities after the test. |

A response such as “make backups” covers only part of the question. Identify what staff can do for passengers during the outage and how the technical service will be brought back.

## Blockchain in a logistics case

**Deck 11, pp. 4–15.** A blockchain is a shared ledger maintained under agreed validation rules. The first block is the genesis block. The lecture’s block diagram includes **transaction data, its hash, the previous block’s hash, a timestamp and a nonce**. The previous-hash link makes alteration of an earlier record detectable across later blocks. A nonce is an input used by the proof-of-work example. The consensus method depends on the network.

For the logistics exercise, picture a shipment handed from a manufacturer to a carrier and then to a retailer. A participant records which shipment changed hands, when and between whom. Participants validate a proposed entry under the network rules. An accepted block links to the previous one and the updated record is shared. If the recorded shipment needs a correction, append a correcting transaction so the history remains auditable. A smart contract could release a payment once agreed evidence of delivery is accepted. Bitcoin is a digital-currency application. A ledger for shipments need not use a public currency.

Connect the proposed feature to an operational problem. Shared records can reduce reconciliation between partners, and a tamper-evident history can help investigate a dispute. The physical scan can still be wrong. The firm needs trustworthy inputs, agreed access and correction procedures, integration with existing systems and partners willing to participate. Answer both the benefit and the implementation challenge when the question asks for them.

## The six data protection principles

**Deck 11, pp. 17–24.** The course applies the six Hong Kong Data Protection Principles under the Personal Data (Privacy) Ordinance to classroom cases. Work from the specific act in the question, give the principle and explain the connection.

| Principle | Question to ask | Classroom-style example |
|---|---|---|
| DPP1, purpose and manner of collection | Is collection fair, necessary for the stated function and properly explained when it happens? | A job form requests relevant qualifications and tells the applicant why they are collected. |
| DPP2, accuracy and duration of retention | Is the data accurate, and is it kept only as long as needed? | A clinic needs a retention schedule and a process for disposing of records whose purpose has ended. |
| DPP3, use of data | Is the proposed use the original or directly related purpose, or is appropriate consent needed for a new purpose? | Using delivery contact details to fulfil an order differs from selling them to a marketing firm. |
| DPP4, security | What safeguards protect against unauthorised access, disclosure, alteration or loss? | Restrict access, protect records and monitor unusual exports of customer data. |
| DPP5, openness | Can people find out what data is held, why and how the organisation handles it? | Publish and update a clear account of data practices when a feature changes them. |
| DPP6, access and correction | Can the individual request access to their data and ask for an error to be corrected? | Provide a way for a customer to inspect and correct an inaccurate address. |

**Worked slide cases.** A bank employee sells customer details to an outside marketer. The key identifies **DPP3** for the unrelated use and **DPP4** for the unauthorised disclosure. A clinic retaining records indefinitely, including those of people absent for 30 years, is keyed to **DPP2**. A platform starts collecting precise location without telling people at collection or updating its privacy policy. The two distinct facts support **DPP1** and **DPP5** respectively. To test understanding, change one fact. If the issue is a user being refused access to their own record, examine **DPP6**.

Deck 11 closes by distinguishing industrial property (such as patents, trademarks and industrial designs) from copyright in original expression such as writing, artwork or software. For an exam case, identify the particular asset before naming the category. The references to other jurisdictions on the slides are course comparisons.
