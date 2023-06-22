ForgeRock has made the Helm artifacts available to help you with your deployments. Before performing a deployment using these artifacts, you will need to add the ForgeRock Helm artifactory repository to your local/build machine. This will enable you to consume the published Helm charts.

You can do this using the following commands:

```
helm repo add forgerock-helm https://maven.forgerock.org/artifactory/forgerock-helm-virtual/ --username [backstage_username]  --password [backstage_password]

helm repo update
```

> **NOTE**: You must have a valid ForgeRock [subscription](https://backstage.forgerock.com/knowledge/kb/article/a57648047#XAYQfS) to obtain the `backstage_username` and `backstage_password` values.