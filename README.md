# GitOps Test
```text
webapp-gitops/
├── charts/
│   └── webapp-stack/          # your chart (Chart.yaml, values.yaml, templates/)
├── environments/
│   └── dev/
│       └── values.yaml       # only what differs for original environment
└── argocd/
    └── application.yaml       # Step 9
```
