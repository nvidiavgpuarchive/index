
[NonDriver](/README.es.md)  >  [Container](/i18n/es/index/NonDriver/Container.md)  >  **NLS License Server (DLS) 3.5.1 for Container Platforms and In-Place Upgrades**


### nls-3.5.1-bios.zip

| **Tamaño del archivo** | **Torrent**  | **Enlace HTTP** | **Internet Archive** |
|:-------------:|:------------:|:-------------:|:--------------------:|
| 666.82 MB |  [Descargar](https://archive.org/download/nvgpu_nls-3.5.1-bios.zip_i4yud9ul/nvgpu_nls-3.5.1-bios.zip_i4yud9ul_archive.torrent)       | [Descargar](https://archive.org/download/nvgpu_nls-3.5.1-bios.zip_i4yud9ul/nls-3.5.1-bios.zip) | [Ver página](https://archive.org/details/nvgpu_nls-3.5.1-bios.zip_i4yud9ul)       |

#### Metadatos

<table>
<tr><td><strong>Nombre</strong></td><td>DLS 3.5.1 for Containers</td></tr>
<tr><td><strong>Fecha de publicación</strong></td><td>2025-08-22</td></tr>
<tr><td><strong>Tipo de descarga</strong></td><td>Image</td></tr>
<tr><td><strong>Tipo de enlace</strong></td><td>Preferred</td></tr>
<tr><td><strong>Plataforma</strong></td><td>Container</td></tr>
<tr><td><strong>Categoría</strong></td><td>NonDriver</td></tr>
<tr><td><strong>Formato de suma de verificación</strong></td><td>MD5</td></tr>
</table>

#### Contenido del zip

*Suma de verificación MD5: `cbef10fa3b630bfa15f7c87ec3b65dba`*

```text
nls-3.5.1-bios/
nls-3.5.1-bios/upgrade/
nls-3.5.1-bios/upgrade/applicationStartup.sh
nls-3.5.1-bios/upgrade/confirm_dls_upgrade.sh
nls-3.5.1-bios/upgrade/reset_dls_upgrade.sh
nls-3.5.1-bios/upgrade/docker-compose-upgrade.yml
nls-3.5.1-bios/upgrade/applianceOperations.service
nls-3.5.1-bios/upgrade/clean_dls_upgrade.sh
nls-3.5.1-bios/upgrade/upgrade_dls_containers.sh
nls-3.5.1-bios/upgrade/docker-compose.yml
nls-3.5.1-bios/upgrade/upgradeContainer.service
nls-3.5.1-bios/upgrade/applianceOperations.sh
nls-3.5.1-bios/podman/
nls-3.5.1-bios/podman/postgres-nls-si-0-deployment/
nls-3.5.1-bios/podman/postgres-nls-si-0-deployment/compose.yml
nls-3.5.1-bios/podman/nls-si-0-deployment/
nls-3.5.1-bios/podman/nls-si-0-deployment/compose.yml
nls-3.5.1-bios/VERSION
nls-3.5.1-bios/docker/
nls-3.5.1-bios/docker/docker-compose.yml
nls-3.5.1-bios/dls_pgsql_3.5.1.tar.gz
nls-3.5.1-bios/dls_upgrade_3.5.1.tar.gz
nls-3.5.1-bios/kubernetes/
nls-3.5.1-bios/kubernetes/helm-charts/
nls-3.5.1-bios/kubernetes/helm-charts/dls-appliance/
nls-3.5.1-bios/kubernetes/helm-charts/dls-appliance/templates/
nls-3.5.1-bios/kubernetes/helm-charts/dls-appliance/templates/service.yaml
nls-3.5.1-bios/kubernetes/helm-charts/dls-appliance/templates/pvc.yaml
nls-3.5.1-bios/kubernetes/helm-charts/dls-appliance/templates/deployment.yaml
nls-3.5.1-bios/kubernetes/helm-charts/dls-appliance/templates/pv.yaml
nls-3.5.1-bios/kubernetes/helm-charts/dls-appliance/.helmignore
nls-3.5.1-bios/kubernetes/helm-charts/dls-appliance/values.yaml
nls-3.5.1-bios/kubernetes/helm-charts/dls-appliance/Chart.yaml
nls-3.5.1-bios/kubernetes/nls-si-0-deployment.yaml
nls-3.5.1-bios/kubernetes/postgres-nls-si-0-deployment.yaml
nls-3.5.1-bios/kubernetes/components/
nls-3.5.1-bios/kubernetes/components/postgres-nls-si-0-service.yaml
nls-3.5.1-bios/kubernetes/components/back-tier-networkpolicy.yaml
nls-3.5.1-bios/kubernetes/components/pvc/
nls-3.5.1-bios/kubernetes/components/pvc/configurations-persistentvolumeclaim.yaml
nls-3.5.1-bios/kubernetes/components/pvc/rabbitmq-data-persistentvolumeclaim.yaml
nls-3.5.1-bios/kubernetes/components/pvc/postgres-data-persistentvolumeclaim.yaml
nls-3.5.1-bios/kubernetes/components/pvc/logs-persistentvolumeclaim.yaml
nls-3.5.1-bios/kubernetes/components/nls-si-0-service.yaml
nls-3.5.1-bios/kubernetes/components/pv/
nls-3.5.1-bios/kubernetes/components/pv/logs-persistent-volume.yaml
nls-3.5.1-bios/kubernetes/components/pv/configurations-persistent-volume.yaml
nls-3.5.1-bios/kubernetes/components/pv/rabbitmq-data-persistent-volume.yaml
nls-3.5.1-bios/kubernetes/components/pv/postgres-data-persistent-volume.yaml
nls-3.5.1-bios/openshift/
nls-3.5.1-bios/openshift/nls-si-0-deployment.yaml
nls-3.5.1-bios/openshift/postgres-nls-si-0-deployment.yaml
nls-3.5.1-bios/openshift/components/
nls-3.5.1-bios/openshift/components/postgres-nls-si-0-service.yaml
nls-3.5.1-bios/openshift/components/back-tier-networkpolicy.yaml
nls-3.5.1-bios/openshift/components/pvc/
nls-3.5.1-bios/openshift/components/pvc/configurations-persistentvolumeclaim.yaml
nls-3.5.1-bios/openshift/components/pvc/rabbitmq-data-persistentvolumeclaim.yaml
nls-3.5.1-bios/openshift/components/pvc/postgres-data-persistentvolumeclaim.yaml
nls-3.5.1-bios/openshift/components/pvc/logs-persistentvolumeclaim.yaml
nls-3.5.1-bios/openshift/components/nls-si-0-service.yaml
nls-3.5.1-bios/openshift/components/pv/
nls-3.5.1-bios/openshift/components/pv/logs-persistent-volume.yaml
nls-3.5.1-bios/openshift/components/pv/configurations-persistent-volume.yaml
nls-3.5.1-bios/openshift/components/pv/rabbitmq-data-persistent-volume.yaml
nls-3.5.1-bios/openshift/components/pv/postgres-data-persistent-volume.yaml
nls-3.5.1-bios/tanzu/
nls-3.5.1-bios/tanzu/nls-si-0-deployment.yaml
nls-3.5.1-bios/tanzu/postgres-nls-si-0-deployment.yaml
nls-3.5.1-bios/tanzu/components/
nls-3.5.1-bios/tanzu/components/configurations-persistentvolumeclaim.yaml
nls-3.5.1-bios/tanzu/components/rabbitmq-data-persistentvolumeclaim.yaml
nls-3.5.1-bios/tanzu/components/postgres-nls-si-0-service.yaml
nls-3.5.1-bios/tanzu/components/postgres-data-persistentvolumeclaim.yaml
nls-3.5.1-bios/tanzu/components/back-tier-networkpolicy.yaml
nls-3.5.1-bios/tanzu/components/logs-persistentvolumeclaim.yaml
nls-3.5.1-bios/tanzu/components/nls-si-0-service.yaml
nls-3.5.1-bios/dls_appliance_3.5.1.tar.gz
```

<sub>También en: [English](/details/07a8ce_NLS_License_Server_(DLS)_3.5.1_for_Container_Platforms_and_In-Place_Upgrades.md) · [简体中文](/i18n/zh-CN/details/07a8ce_NLS_License_Server_(DLS)_3.5.1_for_Container_Platforms_and_In-Place_Upgrades.md) · [Français](/i18n/fr/details/07a8ce_NLS_License_Server_(DLS)_3.5.1_for_Container_Platforms_and_In-Place_Upgrades.md) · [Русский](/i18n/ru/details/07a8ce_NLS_License_Server_(DLS)_3.5.1_for_Container_Platforms_and_In-Place_Upgrades.md)</sub>
