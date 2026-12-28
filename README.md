<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/leader-route-dark.svg">
  <img src="assets/leader-route-light.svg" width="100%" alt="Mouloud Hasrane — three Raft nodes elect a leader and the Caddy route draws to it above the name">
</picture>

# Backend engineer, from routes to consensus.

Mouloud Hasrane builds NestJS/TypeScript backends and Go distributed systems. Based in Algeria. **Open to backend roles.**

<p>
<a href="https://www.linkedin.com/in/mouloud-hasrane"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/btn-linkedin-dark.svg">
  <img src="assets/btn-linkedin-light.svg" height="36" align="top" alt="LinkedIn">
</picture></a>
<a href="https://mouloud.foo"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/btn-website-dark.svg">
  <img src="assets/btn-website-light.svg" height="36" align="top" alt="mouloud.foo — personal site">
</picture></a>
</p>

## Selected work

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/raft-dark.svg">
  <img src="assets/raft-light.svg" width="100%" alt="Raft diagram: client through Caddy on port 8080 to the leader node, log replicated to the followers">
</picture>

### Raft — consensus, from the paper

Solo project. A from-scratch Go implementation of Raft: leader election, log replication and persistence, with a small key-value state machine (set, increment, delete) over HTTP. Nodes talk gRPC; Caddy is pushed to the current leader whenever leadership changes, so clients always land on the node that can commit. Dynamic membership is not implemented yet — this is an educational build, kept close to Ongaro and Ousterhout's paper.

[Code](https://github.com/mouloud240/raft-implemenation)

```sh
just up
curl -i -X POST localhost:8080/set -d '{"key":"a","value":1,"operation":0}'
```

<table>
<tr>
<td width="50%" valign="top">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/nestforge-dark.svg">
  <img src="assets/nestforge-light.svg" width="100%" alt="NestForge flow: create-nestforge scaffolds a NestJS base template with an optional GraphQL overlay">
</picture>

<h3><a href="https://github.com/mouloud240/NestForge">NestForge</a></h3>
<p>Solo project. An open-source CLI that scaffolds a production-ready NestJS backend: a REST base with auth, sessions, background jobs and Docker included, and an optional GraphQL layer on top. Answer a few prompts — or pass flags in CI — and build on a working app instead of a blank folder.</p>
<p><a href="https://github.com/mouloud240/NestForge">Code</a> · <a href="https://www.npmjs.com/package/create-nestforge">npm</a> · <a href="https://nestforge.mouloud.foo">Site</a></p>

</td>
<td width="50%" valign="top">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/portd-dark.svg">
  <img src="assets/portd-light.svg" width="100%" alt="PortD dashboard: project hub overview with active projects, used ports and project lifecycle">
</picture>

<h3><a href="https://github.com/mouloud240/PortD">PortD</a></h3>
<p>Solo project. A Go project hub for intern projects: it registers projects, discovers which ports are actually listening, and gives each one a stable Caddy-routed URL — so nobody has to remember raw host-and-port combinations, or edit config per project. Server-rendered with templ, sqlc and SQLite.</p>
<p><a href="https://github.com/mouloud240/PortD">Code</a></p>

</td>
</tr>
</table>

**Tools:** TypeScript · NestJS · Go · PostgreSQL · Prisma · Redis · GraphQL · gRPC · Docker · Caddy

Open to backend roles — fastest way to reach me is [LinkedIn](https://www.linkedin.com/in/mouloud-hasrane).
