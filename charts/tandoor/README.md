# tandoor

![Version: 1.2.1](https://img.shields.io/badge/Version-1.2.1-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 2.7.9](https://img.shields.io/badge/AppVersion-2.7.9-informational?style=flat-square)

Tandoor Recipes - A recipe management application for Kubernetes

**Homepage:** <https://github.com/Baconing/charts>

## Maintainers

| Name | Email | Url |
| ---- | ------ | --- |
| Baconing | <iam@baconi.ng> |  |
| Richard Tomik | <no@m.com> |  |

## Source Code

* <https://github.com/Baconing/charts/tree/master/charts/tandoor>
* <https://github.com/rtomik/helm-charts/tree/master/charts/tandoor>
* <https://github.com/TandoorRecipes/recipes>

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| affinity | object | `{}` |  |
| autoscaling.enabled | bool | `false` |  |
| autoscaling.maxReplicas | int | `3` |  |
| autoscaling.minReplicas | int | `1` |  |
| autoscaling.targetCPUUtilizationPercentage | int | `80` |  |
| autoscaling.targetMemoryUtilizationPercentage | int | `80` |  |
| config.ai.creditsMonthly | int | `100` |  |
| config.ai.enabled | bool | `false` |  |
| config.ai.rateLimit | string | `"60/hour"` |  |
| config.allowedHosts | string | `"*"` |  |
| config.commentPrefDefault | bool | `true` |  |
| config.corsAllowOrigins | bool | `false` |  |
| config.csrfTrustedOrigins | string | `""` |  |
| config.debug | bool | `false` |  |
| config.debugToolbar | bool | `false` |  |
| config.disableExternalConnectors | bool | `false` |  |
| config.drfThrottleRecipeUrlImport | string | `"60/hour"` |  |
| config.email.accountEmailSubjectPrefix | string | `"[Tandoor Recipes]"` |  |
| config.email.defaultFrom | string | `"webmaster@localhost"` |  |
| config.email.existingSecret | string | `""` |  |
| config.email.host | string | `""` |  |
| config.email.password | string | `""` |  |
| config.email.passwordKey | string | `"email-password"` |  |
| config.email.port | int | `25` |  |
| config.email.useSsl | bool | `false` |  |
| config.email.useTls | bool | `false` |  |
| config.email.user | string | `""` |  |
| config.enableMetrics | bool | `false` |  |
| config.enablePdfExport | bool | `false` |  |
| config.enableSignup | bool | `false` |  |
| config.exportFileCacheDuration | int | `600` |  |
| config.externalConnectorsQueueSize | int | `100` |  |
| config.fdcApiKey | string | `"DEMO_KEY"` |  |
| config.forceThemeFromSpace | int | `0` |  |
| config.fractionPrefDefault | bool | `false` |  |
| config.gunicornLogLevel | string | `"info"` |  |
| config.gunicornMedia | int | `0` |  |
| config.gunicornThreads | int | `2` |  |
| config.gunicornTimeout | int | `30` |  |
| config.gunicornWorkers | int | `3` |  |
| config.hcaptcha.existingSecret | string | `""` |  |
| config.hcaptcha.secret | string | `""` |  |
| config.hcaptcha.secretKeyKey | string | `"hcaptcha-secret"` |  |
| config.hcaptcha.siteKey | string | `""` |  |
| config.imprintUrl | string | `""` |  |
| config.ldap.bindDn | string | `""` |  |
| config.ldap.bindPassword | string | `""` |  |
| config.ldap.bindPasswordFile | string | `""` |  |
| config.ldap.bindPasswordKey | string | `"ldap-bind-password"` |  |
| config.ldap.enabled | bool | `false` |  |
| config.ldap.existingSecret | string | `""` |  |
| config.ldap.serverUri | string | `""` |  |
| config.ldap.startTls | bool | `false` |  |
| config.ldap.tlsCacertFile | string | `""` |  |
| config.ldap.userSearchBaseDn | string | `""` |  |
| config.logLevel | string | `"WARNING"` |  |
| config.maxOwnedSpacesPrefDefault | int | `100` |  |
| config.privacyUrl | string | `""` |  |
| config.ratelimitUrlImportRequests | string | `""` |  |
| config.remoteUserAuth | bool | `false` |  |
| config.s3.accessKey | string | `""` |  |
| config.s3.accessKeyKey | string | `"s3-access-key"` |  |
| config.s3.bucketName | string | `""` |  |
| config.s3.customDomain | string | `""` |  |
| config.s3.enabled | bool | `false` |  |
| config.s3.endpointUrl | string | `""` |  |
| config.s3.existingSecret | string | `""` |  |
| config.s3.querystringAuth | bool | `true` |  |
| config.s3.querystringExpire | int | `3600` |  |
| config.s3.regionName | string | `""` |  |
| config.s3.secretAccessKey | string | `""` |  |
| config.s3.secretAccessKeyKey | string | `"s3-secret-access-key"` |  |
| config.scriptName | string | `""` |  |
| config.secretKey.existingSecret | string | `""` |  |
| config.secretKey.secretKey | string | `"secret-key"` |  |
| config.secretKey.value | string | `""` |  |
| config.sessionCookieDomain | string | `""` |  |
| config.sessionCookieName | string | `"sessionid"` |  |
| config.shoppingMinAutosyncInterval | int | `5` |  |
| config.social | object | `{"defaultAccess":false,"defaultGroup":"guest","emailAuthentication":false,"emailAuthenticationAutoConnect":false,"onlySocialAccounts":false,"providers":[]}` | Social authentication |
| config.social.defaultAccess | bool | `false` | Assign new social-login users access to the first existing space. |
| config.social.defaultGroup | string | `"guest"` | Group to assign when defaultAccess is enabled. |
| config.social.emailAuthentication | bool | `false` | Allow users to authenticate with a social account using their email address. |
| config.social.emailAuthenticationAutoConnect | bool | `false` | Automatically connect social accounts when email addresses match. |
| config.social.onlySocialAccounts | bool | `false` | Disallow local accounts and require social account authentication. |
| config.social.providers | list | `[]` | OIDC providers; clientSecret accepts a string or {existingSecret, secretKey}. |
| config.sortTreeByName | bool | `false` |  |
| config.spaceDefaultAllowSharing | bool | `true` |  |
| config.spaceDefaultMaxFiles | int | `0` |  |
| config.spaceDefaultMaxRecipes | int | `0` |  |
| config.spaceDefaultMaxUsers | int | `0` |  |
| config.sqlDebug | bool | `false` |  |
| config.stickyNavPrefDefault | bool | `true` |  |
| config.tandoorPort | int | `8080` |  |
| config.termsUrl | string | `""` |  |
| config.timezone | string | `"UTC"` |  |
| config.unauthenticatedThemeFromSpace | int | `0` |  |
| containerSecurityContext.allowPrivilegeEscalation | bool | `false` |  |
| containerSecurityContext.readOnlyRootFilesystem | bool | `false` |  |
| containerSecurityContext.runAsGroup | int | `0` |  |
| containerSecurityContext.runAsUser | int | `0` |  |
| env | list | `[]` |  |
| extraEnvFrom | list | `[]` |  |
| extraInitContainers | list | `[]` |  |
| extraVolumeMounts | list | `[]` |  |
| extraVolumes | list | `[]` |  |
| fullnameOverride | string | `""` |  |
| image.pullPolicy | string | `"IfNotPresent"` |  |
| image.repository | string | `"vabene1111/recipes"` |  |
| image.tag | string | `"2.7.8"` |  |
| ingress.annotations."traefik.ingress.kubernetes.io/router.entrypoints" | string | `"websecure"` |  |
| ingress.className | string | `""` |  |
| ingress.enabled | bool | `false` |  |
| ingress.hosts[0].host | string | `"tandoor.domain.com"` |  |
| ingress.hosts[0].paths[0].path | string | `"/"` |  |
| ingress.hosts[0].paths[0].pathType | string | `"Prefix"` |  |
| ingress.tls[0].hosts[0] | string | `"tandoor.domain.com"` |  |
| nameOverride | string | `""` |  |
| nodeSelector | object | `{}` |  |
| persistence.mediafiles.accessMode | string | `"ReadWriteOnce"` |  |
| persistence.mediafiles.annotations | object | `{}` |  |
| persistence.mediafiles.enabled | bool | `true` |  |
| persistence.mediafiles.existingClaim | string | `""` |  |
| persistence.mediafiles.size | string | `"5Gi"` |  |
| persistence.mediafiles.storageClass | string | `""` |  |
| persistence.staticfiles.accessMode | string | `"ReadWriteOnce"` |  |
| persistence.staticfiles.annotations | object | `{}` |  |
| persistence.staticfiles.enabled | bool | `true` |  |
| persistence.staticfiles.existingClaim | string | `""` |  |
| persistence.staticfiles.size | string | `"1Gi"` |  |
| persistence.staticfiles.storageClass | string | `""` |  |
| podSecurityContext.fsGroup | int | `0` |  |
| postgresql.database | string | `"tandoor"` |  |
| postgresql.existingSecret | string | `""` |  |
| postgresql.host | string | `"postgresql.default.svc.cluster.local"` |  |
| postgresql.password | string | `""` |  |
| postgresql.passwordKey | string | `"postgresql-password"` |  |
| postgresql.port | int | `5432` |  |
| postgresql.username | string | `"tandoor"` |  |
| probes.liveness.enabled | bool | `true` |  |
| probes.liveness.failureThreshold | int | `6` |  |
| probes.liveness.initialDelaySeconds | int | `30` |  |
| probes.liveness.path | string | `"/"` |  |
| probes.liveness.periodSeconds | int | `10` |  |
| probes.liveness.successThreshold | int | `1` |  |
| probes.liveness.timeoutSeconds | int | `5` |  |
| probes.readiness.enabled | bool | `true` |  |
| probes.readiness.failureThreshold | int | `3` |  |
| probes.readiness.initialDelaySeconds | int | `15` |  |
| probes.readiness.path | string | `"/"` |  |
| probes.readiness.periodSeconds | int | `5` |  |
| probes.readiness.successThreshold | int | `1` |  |
| probes.readiness.timeoutSeconds | int | `3` |  |
| replicaCount | int | `1` |  |
| revisionHistoryLimit | int | `3` |  |
| service.port | int | `8080` |  |
| service.type | string | `"ClusterIP"` |  |
| tolerations | list | `[]` |  |

----------------------------------------------
Autogenerated from chart metadata using [helm-docs v1.14.2](https://github.com/norwoodj/helm-docs/releases/v1.14.2)
