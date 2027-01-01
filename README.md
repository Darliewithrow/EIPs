# Ethereum Improvement Proposals (EIPs)

[![GitHub contributors](https://img.shields.io/github/contributors/ethereum/EIPs)](https://github.com/ethereum/EIPs/graphs/contributors)
[![GitHub commit activity](https://img.shields.io/github/commit-activity/m/ethereum/EIPs)](https://github.com/ethereum/EIPs/graphs/contributors)
[![GitHub stars](https://img.shields.io/github/stars/ethereum/EIPs?style=social)](https://github.com/ethereum/EIPs/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/ethereum/EIPs?style=social)](https://github.com/ethereum/EIPs/network/members)
[![GitHub issues by-label](https://img.shields.io/github/issues/ethereum/EIPs/e-last-call)](https://github.com/ethereum/EIPs/issues?q=is%3Aissue+is%3Aopen+label%3Ae-last-call)
[![GitHub issues by-label](https://img.shields.io/github/issues/ethereum/EIPs/e-review)](https://github.com/ethereum/EIPs/issues?q=is%3Aissue+is%3Aopen+label%3Ae-review)

Ethereum Improvement Proposals (EIPs) describe standards for the Ethereum platform, including core protocol specifications, client APIs, and contract standards.

## Contributing

1. Review [EIP-1](https://eips.ethereum.org/EIPS/eip-1).
2. Fork the repository by clicking "Fork" in the top right.
3. Add your EIP to your fork of the repository. There is a [template EIP here](https://github.com/ethereum/EIPs/blob/master/eip-template.md).
4. Submit a Pull Request to Ethereum's [EIPs repository](https://github.com/ethereum/EIPs).

Your first PR should be a first draft of the final EIP. It must meet the formatting criteria enforced by the build (largely, correct metadata in the header). An editor will manually review the first PR for a new EIP and merge it when it is ready. Make sure you include a `discussions-to` header with the URL to a discussion forum or GitHub issue where people can discuss the EIP as a whole.

If your EIP requires images, the image files should be included in a subdirectory of the `assets` folder for that EIP as follow: `assets/eip-####` (for EIP **####**). When linking to an image in the EIP, use relative links such as `../assets/eip-####/image.png`.

When you believe your EIP is mature and ready to progress past the draft stage, you should open an issue requesting Last Call status (see [EIP-1](https://eips.ethereum.org/EIPS/eip-1#eip-process) for details).

If possible, we encourage you to add an implementation to the EIP repository. Implementations include, but are not limited to, proof-of-concept code, libraries, and clients. Such implementations should be placed in the `assets/eip-####/` directory. For example, see the implementation for [EIP-3076](https://github.com/ethereum/EIPs/tree/master/assets/eip-3076).

## EIP Status Terms

* **Idea** - An idea that is pre-draft. This is not tracked within the EIP Repository.
* **Draft** - The first formally tracked stage of an EIP in development.
* **Review** - An EIP Author marks an EIP as ready for and requesting Peer Review.
* **Last Call** - This is the final review window for an EIP before moving to FINAL. A reviewer will list this EIP with a review end date (`last-call-deadline`), typically 14 days later.
  * If this period results in necessary normative changes it will revert the EIP to Review.
* **Final** - This EIP represents the final standard. A Final EIP exists in a state of finality and should only be updated to correct errata and add non-normative clarifications.
* **Stagnant** - Any EIP in Draft or Review if inactive for a period of 6 months or greater is moved to Stagnant. An EIP may be resurrected from this state by Authors or EIP Editors through moving it back to Draft or its earlier status. If not removed from stagnancy, a proposal may stay forever in this status. Reviewers should consider this as not ready for implementation.
* **Withdrawn** - The EIP Author(s) have withdrawn the proposed EIP. This state has finality and can no longer be resurrected using this EIP number. If the idea is pursued at a later date it is considered a new proposal.
* **Living** - A special status for EIPs that are designed to be continually updated and not reach a state of finality. This includes most notably EIP-1.

## EIP Types

* **Standards Track** - Describes any change that affects most or all Ethereum implementations, such as a change to the network protocol, a change in block or transaction validity rules, proposed application standards/conventions, or any change or addition that affects the interoperability of applications using Ethereum. Furthermore Standard EIPs can be broken down into the following categories.
  * **Core** - Improvements requiring a consensus fork (e.g. [EIP-5](https://eips.ethereum.org/EIPS/eip-5), [EIP-101](https://eips.ethereum.org/EIPS/eip-101)), as well as changes that are not necessarily consensus critical but may be relevant to "core dev" discussions (for example, the miner/node strategy changes 2, 3, 4 of [EIP-86](https://eips.ethereum.org/EIPS/eip-86)).
  * **Networking** - Includes improvements around [devp2p](https://github.com/ethereum/devp2p) ([EIP-8](https://eips.ethereum.org/EIPS/eip-8)) and [Light Ethereum Subprotocol](https://github.com/ethereum/go-ethereum/wiki/Light-client-protocol), as well as proposed improvements to network protocol specifications of [whisper](https://github.com/ethereum/wiki/wiki/Whisper) and [swarm](https://github.com/ethereum/swarm).
  * **Interface** - Includes improvements around client [API/RPC](https://ethereum.org/en/developers/docs/apis/json-rpc/) specifications and standards, and also certain language-level standards like method names ([EIP-6](https://eips.ethereum.org/EIPS/eip-6)) and contract ABIs. The label "interface" aligns with the [interfaces repo](https://github.com/ethereum/interfaces) and discussion should primarily occur in that repository before an EIP is submitted to the EIPs repository.
  * **ERC** - Application-level standards and conventions, including contract standards such as token standards ([EIP-20](https://eips.ethereum.org/EIPS/eip-20)), name registries ([EIP-137](https://eips.ethereum.org/EIPS/eip-137)), URI schemes ([EIP-681](https://eips.ethereum.org/EIPS/eip-681)), library/package formats ([EIP-190](https://eips.ethereum.org/EIPS/eip-190)), and wallet formats ([EIP-85](https://eips.ethereum.org/EIPS/eip-85)).
* **Meta** - Describes a process surrounding Ethereum or proposes a change to (or an event in) a process. Process EIPs are like Standards Track EIPs but apply to areas other than the Ethereum protocol itself. They may propose an implementation, but not to Ethereum's codebase; they often require community consensus; unlike Informational EIPs, they are more than recommendations, and users are typically not free to ignore them. Examples include procedures, guidelines, changes to the decision-making process, and changes to the tools or environment used in Ethereum development. Any meta-EIP is also considered a Process EIP.
* **Informational** - Describes a Ethereum design issue, or provides general guidelines or information to the Ethereum community, but does not propose a new feature. Informational EIPs do not necessarily represent Ethereum community consensus or a recommendation, so users and implementers are free to ignore Informational EIPs or follow their advice.

## Validation

EIPs must pass some validation tests. The EIP repository ensures this by running tests using GitHub Actions. When you submit a pull request, the tests will automatically run and must pass before it is merged. If the tests fail, click the "Details" link to see why. If you need help understanding the failure, you can ask for help on the [EIP Editing Discord](https://discord.gg/tJxK9sNtwc). To run the validation tests locally, see [this guide](https://github.com/ethereum/eipw?tab=readme-ov-file#usage).

## Automerger

The EIP repository has a bot which automatically merges certain pull requests. For the automerger to work, your pull request must meet the following criteria:

- The pull request must only edit existing Draft EIPs.
- The pull request must pass the build.
- You must be the author of every EIP edited in the pull request.
- The author information in the EIP header of every edited EIP must contain your GitHub username or email address inside `<triangular brackets>`.
- The pull request must not update the `status` field of any EIP.

For more information, see [this guide](https://github.com/ethereum/EIP-Bot#eip-1-automerge-bot) for more information about the automerger.

## Other Resources

* [Ethereum Foundation blog](https://blog.ethereum.org/)
* [Ethereum White Paper](https://ethereum.org/whitepaper/)
* [Ethereum Yellow Paper](https://ethereum.github.io/yellowpaper/paper.pdf)
* [All Core Devs](https://github.com/ethereum/pm#ethereum-core-devs-meetings)
* [EIPs Explained](https://ethereum.org/eips/)
* [Ethereum Magicians Forum](https://ethereum-magicians.org/)
* [Ethereum StackExchange](https://ethereum.stackexchange.com)
* [EIP Editing Discord](https://discord.gg/tJxK9sNtwc)
* [EIPs Insight](https://www.eipsinsight.com/)
* [EIP Tools](https://eip.tools)

## Get a Random EIP

You can get a random EIP by visiting https://eips.ethereum.org/random

## Historical Note

EIPs were originally forked from Bitcoin's [BIPs](https://github.com/bitcoin/bips), which were in turn derived from Python's [PEPs](https://www.python.org/dev/peps/).
