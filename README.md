# Ethereum Improvement Proposals (EIPs)

> **_ATTENTION_**: The EIPs repository has recently [undergone](https://github.com/ethereum/EIPs/pull/7206) a separation of ERCs and EIPs. ERCs are now accessible at [https://github.com/ethereum/ercs](https://github.com/ethereum/ercs). All new ERCs and updates to existing ones must be directed at this new repository. The editors apologize for this inconvenience.

The goal of the Ethereum Improvement Proposal (EIP) process is to provide a standardized way to propose, discuss, and implement changes to the Ethereum protocol. [EIP-1](https://eips.ethereum.org/EIPS/eip-1) governs the EIP process.

The [status page](https://eips.ethereum.org/) tracks the status of all EIPs. It is updated automatically when EIPs are merged into this repository. The status page is the canonical source of information about EIPs, and the EIPs themselves are the canonical source of information about the changes they propose.

- **Core** - Improvements requiring a consensus fork (e.g. [EIP-5](https://eips.ethereum.org/EIPS/eip-5), [EIP-101](https://eips.ethereum.org/EIPS/eip-101)), as well as changes that are not necessarily consensus critical but may be relevant to "core dev" discussions (for example, the miner/node strategy changes 2, 3, 4 of [EIP-86](https://eips.ethereum.org/EIPS/eip-86)).
- **Networking** - Includes improvements around [devp2p](https://github.com/ethereum/devp2p) ([EIP-8](https://eips.ethereum.org/EIPS/eip-8)) and [Light Ethereum Subprotocol](https://github.com/ethereum/go-ethereum/wiki/Light-client-protocol), as well as proposed improvements to network protocol specifications of [whisper](https://github.com/ethereum/wiki/wiki/Whisper) and [swarm](https://github.com/ethereum/swarm).
- **Interface** - Includes improvements around client [API/RPC](https://ethereum.org/en/developers/docs/apis/json-rpc/) specifications and standards, and also certain language-level standards like method names ([EIP-6](https://eips.ethereum.org/EIPS/eip-6)) and contract ABIs. The label "interface" aligns with the [interfaces repo](https://github.com/ethereum/interfaces) and discussion should primarily occur in that repository before an EIP is submitted to the EIPs repository.
- **ERCs** - Application-level standards and conventions, including contract standards such as token standards ([EIP-20](https://eips.ethereum.org/EIPS/eip-20)), name registries ([EIP-137](https://eips.ethereum.org/EIPS/eip-137)), URI schemes ([EIP-681](https://eips.ethereum.org/EIPS/eip-681)), library/package formats ([EIP-190](https://eips.ethereum.org/EIPS/eip-190)), and wallet formats ([EIP-85](https://eips.ethereum.org/EIPS/eip-85)).
- **Meta** - Describes a process surrounding Ethereum or proposes a change to (or an event in) a process. Process EIPs are like Standards Track EIPs but apply to areas other than the Ethereum protocol itself. They may propose an implementation, but not to Ethereum's codebase; they often require community consensus; unlike Informational EIPs, they are more than recommendations, and users are typically not free to ignore them. Examples include procedures, guidelines, changes to the decision-making process, and changes to the tools or environment used in Ethereum development. Any meta-EIP is also considered a Process EIP.
- **Informational** - Describes a Ethereum design issue, or provides general guidelines or information to the Ethereum community, but does not propose a new feature. Informational EIPs do not necessarily represent Ethereum community consensus or a recommendation, so users and implementers are free to ignore Informational EIPs or follow their advice.

**Before you write an EIP, please read [EIP-1](https://eips.ethereum.org/EIPS/eip-1) and consider discussing your idea on the [Ethereum Magicians](https://ethereum-magicians.org/) forum or the [All Core Devs](https://github.com/ethereum/pm#ethereum-core-devs-meetings) call.**

Please note that the EIP process is not intended to be a way to propose changes to the Ethereum protocol without community consensus. EIPs are a way to propose, discuss, and implement changes that have community consensus.

If you would like to become an EIP Editor, please read [EIP-5069](./EIPS/eip-5069.md).

## Preferred Citation Format

The canonical URL for an EIP that has achieved draft status or higher is at https://eips.ethereum.org/EIPS/eip-####. If you are citing an EIP in a paper, please use this URL.

Consider any document that is not published on https://eips.ethereum.org/ to be a draft, regardless of its status in this repository.

## Validation and Automerging

All pull requests to this repository are automatically checked for validity and, if they meet certain criteria, are automatically merged. The criteria for automerging are:

- The pull request must only edit existing Draft EIPs.
- The pull request must pass the build.
- You must be the author of every EIP edited in the pull request.
- The author information in the EIP header of every edited EIP must contain your GitHub username or email address inside `<triangular brackets>`.
  - The pull request must not update the `status` field of any EIP.
- The pull request must not change the `discussions-to` field of any EIP.[^1]

[^1]: This is to prevent a malicious actor from changing the discussion URL to a malicious site.
[^2]: This is to prevent a malicious actor from changing the status of an EIP to Final without review.

It is possible to run the EIP validator locally:

Make sure to add cargo's `bin` directory to your `PATH`.

```sh
cargo install eipw
eipw --config ./config/eipw.toml <INPUT FILE / DIRECTORY>
```

## Build the status page locally

### Install prerequisites

1. Open Terminal.

2. Check whether you have Ruby 3.1.4 installed. Later [versions are not supported](https://stackoverflow.com/questions/14351272/undefined-method-exists-for-fileclass-nomethoderror).

   ```sh
   ruby --version
   ```

3. If you don't have Ruby installed, install Ruby 3.1.4.

4. Install Bundler:

   ```sh
   gem install bundler
   ```

5. Install dependencies:

   ```sh
   bundle install
   ```

### Build your local Jekyll site

1. Bundle assets and start the server:

   ```sh
   bundle exec jekyll serve
   ```

2. Preview your local Jekyll site in your web browser at `http://localhost:4000`.

More information on Jekyll and GitHub Pages [here](https://docs.github.com/en/enterprise/2.14/user/articles/setting-up-your-github-pages-site-locally-with-jekyll).
