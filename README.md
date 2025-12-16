# Piraeus LINSTOR - Kubernetes Storage

A Slidev presentation about Piraeus LINSTOR, a kernel-level block storage replication solution for Kubernetes.

## Topics Covered

- What is Piraeus LINSTOR (LINSTOR + DRBD + Piraeus Operator)
- Technology Stack and Architecture
- Performance Benefits (182% faster than Ceph, 34% less CPU)
- Core Features (storage backends, replication protocols, HA)
- Volume Provisioning Workflow
- Ideal Use Cases (databases, message queues, edge computing)
- Real-World Deployments (WEDOS, 911 dispatch, etc.)
- LINSTOR vs Rook-Ceph Comparison
- Resource Consumption Comparison
- About LINBIT (company behind DRBD/LINSTOR)

## Running the Presentation

```bash
# Install dependencies
pnpm install

# Start dev server
pnpm dev

# Visit http://localhost:3030
```

## Exporting

```bash
# Export to PDF
pnpm export

# Export to PNG images
pnpm export --format png
```

## Built With

- [Slidev](https://sli.dev/) - Presentation framework for developers
- [Mermaid](https://mermaid.js.org/) - Diagrams and charts
- [Unsplash](https://unsplash.com/) - Stock images

## Image Credits

Images from Unsplash by:
- imgix
- Conny Schneider
- Isaac Maffeis
- Kier in Sight Archives
- Shawn Day
- Logan Voss

## Resources

- [Piraeus.io](https://piraeus.io) - Official Piraeus documentation
- [LINBIT DRBD User Guide](https://linbit.com/drbd-user-guide)
- [Piraeus Operator GitHub](https://github.com/piraeusdatastore/piraeus-operator)
- [LINBIT Forums](https://forums.linbit.com)
