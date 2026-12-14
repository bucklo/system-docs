# Diagram rules

Diagrams are the fastest way to give a newcomer a mental model. They are also
the fastest way to mislead one. Follow these rules.

## General rules

1. **One question per diagram.** Put the question in the title, for example
   "How does a change reach a hosted cluster?". If a diagram answers two
   questions, split it.
2. **Small.** Aim for at most about 12 boxes. If more are needed, zoom out (group
   into a subgraph) or split into a second diagram.
3. **Label every arrow** with what flows and, where it matters, the protocol or
   port: `"OIDC (443)"`, `"BGP"`, `"git pull"`.
4. **Arrow direction = direction of the request or the data**, applied the
   same way in every diagram. Say which in a one-line legend if it is ambiguous.
5. **Same name, same thing.** Box names match the glossary and the config.
6. **Explain in text too.** Follow each diagram with 2–5 sentences or numbered
   steps. A diagram alone is not accessible and is hard to search.
7. **Source of truth.** Draw only what is confirmed in the fact list. Mark
   unconfirmed boxes or links with `?` in the label and an Unverified note below.

## Which diagram for which question

| Question | Diagram |
|---|---|
| What is this system and what does it talk to? | Context (C4 level 1) |
| What are its main parts and where do they run? | Container / deployment (C4 level 2 or deployment view) |
| What happens, step by step, when X occurs? | Sequence diagram |
| How is the network laid out? | Network/topology flowchart (see below) |
| What states can a resource be in? | State diagram |
| Who owns which part? | Table, not a diagram |

Match the level to the audience: managers and customers usually need only the
context view; engineers need context, containers and the key flows.

## Mermaid conventions

Use fenced code blocks with the `mermaid` language tag. GitHub and GitLab render
them inline.

Syntax safety (prevents most rendering failures):

- Put every label that contains spaces or punctuation in double quotes:
  `A["Hub cluster (OCP 4.x)"]`.
- Node IDs: letters, digits and underscores only. No spaces, no hyphens.
- Avoid the bare word `end` as a node ID or label; it closes subgraphs.
- Close every `subgraph` with `end`.
- Line breaks inside labels: `<br/>`.
- Render the diagram before finishing (Mermaid live editor, the repo's preview,
  or `npx -y @mermaid-js/mermaid-cli -i in.md -o out.svg`) when tools allow.

Mermaid's dedicated C4 syntax (`C4Context`, `C4Container`) is experimental and
its layout is hard to control. Prefer a `flowchart` with C4-style labels and
subgraphs as boundaries, as in the examples below.

The examples use an illustrative platform. In real docs, draw only confirmed
facts, and put the diagram's question in the Markdown heading above it.

### Context diagram (C4 level 1 style)

```mermaid
flowchart LR
  dev["Developer<br/>(tenant team)"]:::person
  sre["Platform engineer"]:::person
  sys["Hosted control plane platform<br/>[system]"]:::system
  idp["Keycloak<br/>[external]"]:::ext
  git["Git server<br/>[external]"]:::ext
  vault["OpenBao<br/>[external]"]:::ext

  dev -- "deploys apps via GitOps" --> sys
  sre -- "operates, upgrades" --> sys
  sys -- "OIDC login (443)" --> idp
  sys -- "pulls desired state" --> git
  sys -- "reads secrets (ESO)" --> vault

  classDef person fill:#dbe9f6,stroke:#2b6cb0
  classDef system fill:#2b6cb0,stroke:#1a4971,color:#fff
  classDef ext fill:#eee,stroke:#888
```

### Deployment / container view

```mermaid
flowchart TB
  subgraph hub["Hub cluster"]
    hcpop["HyperShift operator"]
    cp1["Control plane: tenant-a"]
    cp2["Control plane: tenant-b"]
  end
  subgraph wa["Hosted cluster tenant-a (workers)"]
    wa_nodes["Worker nodes"]
  end
  hcpop -- "creates, reconciles" --> cp1
  hcpop -- "creates, reconciles" --> cp2
  wa_nodes -- "kube API (6443)" --> cp1
```

### Sequence diagram for a flow

Number the steps in the text to match the arrows.

```mermaid
sequenceDiagram
  autonumber
  actor Dev as Developer
  participant Git as Git repo
  participant Argo as Argo CD (hub)
  participant HC as Hosted cluster
  Dev->>Git: Merge PR to main
  Argo->>Git: Poll / webhook
  Argo->>HC: Apply manifests
  HC-->>Argo: Health status
  Argo-->>Dev: Sync result (UI / notification)
```

### Network and infrastructure topology

C4 does not cover physical and network layout. Use a flowchart with these
conventions:

- One `subgraph` per site, fabric, VRF or security zone. Nest when needed
  (site, then VRF).
- Label boxes with role and name: `"Leaf pair: leaf-01/02"`.
- Label links with the protocol and what is exchanged: `"eBGP: pod CIDRs"`,
  `"VXLAN EVPN"`, `"iSCSI"`, `"NFS v4.1"`.
- Show addressing (prefixes, VLAN IDs, ASNs) in a reference table next to the
  diagram, not in the boxes.
- Draw separate diagrams for the data path and the management path.

```mermaid
flowchart LR
  subgraph site1["Site 1"]
    subgraph vrf_prod["VRF prod"]
      k8s1["Cluster nodes<br/>(Cilium BGP)"]
    end
    leaf1["Leaf pair: leaf-01/02"]
  end
  subgraph core["DC core"]
    spine["Spines"]
  end
  k8s1 -- "eBGP: LoadBalancer IPs" --> leaf1
  leaf1 -- "VXLAN EVPN" --> spine
```

## When Mermaid is not enough

For large landscapes or many views of one model, Structurizr DSL is a better
tool. Use it only if the team already does, and still put a rendered image
plus the source next to the doc.
