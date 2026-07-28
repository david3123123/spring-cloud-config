# Config repository template

This directory is the content for the separate Config Git repository, not a runtime classpath resource.

1. Create a public GitHub repository, such as `spring-cloud-config`.
2. Copy these YAML files to that repository root and commit them to its default branch (`main`).
3. Set `CONFIG_REPO_URI` to that repository's clone URI before starting `config-service`.

For the dynamic-refresh demonstration, change `user-service.yml`, commit and push, then call `POST http://localhost:8888/actuator/busrefresh`.
