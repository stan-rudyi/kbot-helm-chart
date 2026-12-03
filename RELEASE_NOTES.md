Dear Users,

We are excited to announce the first release of the bot-project! This release marks a significant milestone in our journey to provide multi-arch builds and support for Kubernetes installations.

To make it easier to deploy and manage, we have created a Helm chart that can be used to install and configure the application on Kubernetes clusters. The Helm chart includes all the necessary configurations and dependencies to get you up and running quickly.

In addition to the Helm chart, we have also created a GitHub release that includes the chart package, along with detailed release notes and instructions on how to deploy and use bot-project. This release is available now on our GitHub repository, and we encourage you to check it out.

https://github.com/stan-rudyi/kbot-helm-chart/releases/tag/v1.0.0

To get started, simply download the Helm chart package from the GitHub release page and use it to install the application on your Kubernetes cluster:

```bash
helm install kbot https://github.com/stan-rudyi/kbot-helm-chart/releases/download/v1.0.0/kbot-0.1.0.tgz \
  --set secret.token=<YOUR_TELE_TOKEN>
```

You can also view the release notes for more information on new features, bug fixes, and other changes included in this release.

Thank you for your support and happy deploying!

Best regards!
