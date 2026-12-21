
[NonDriver](/README.es.md)  >  [Container](/i18n/es/index/NonDriver/Container.md)  >  **NLS License Server (DLS) 3.4 for Container Platforms and In-Place Upgrades**


### nls-3.4.0-bios.zip

| **Tamaño del archivo** | **Torrent**  | **Enlace HTTP** | **Internet Archive** |
|:-------------:|:------------:|:-------------:|:--------------------:|
| 678.19 MB |  [Descargar](https://archive.org/download/nvgpu_nls-3.4.0-bios.zip/nvgpu_nls-3.4.0-bios.zip_archive.torrent)       | [Descargar](https://archive.org/download/nvgpu_nls-3.4.0-bios.zip/nls-3.4.0-bios.zip) | [Ver página](https://archive.org/details/nvgpu_nls-3.4.0-bios.zip)       |

#### Metadatos

<table>
<tr><td><strong>Nombre</strong></td><td>DLS 3.4 for Containers</td></tr>
<tr><td><strong>Fecha de publicación</strong></td><td>2024-10-16</td></tr>
<tr><td><strong>Tipo de descarga</strong></td><td>Image</td></tr>
<tr><td><strong>Tipo de enlace</strong></td><td>Preferred</td></tr>
<tr><td><strong>Plataforma</strong></td><td>Container</td></tr>
<tr><td><strong>Categoría</strong></td><td>NonDriver</td></tr>
<tr><td><strong>Formato de suma de verificación</strong></td><td>MD5</td></tr>
</table>

#### Contenido del zip

*Suma de verificación MD5: `a46d0fc65b03979246f45a7b0f1c2a21`*

```text
nls-3.4.0-bios/
nls-3.4.0-bios/dls_pgsql_3.4.0.tar.gz
nls-3.4.0-bios/tanzu/
nls-3.4.0-bios/tanzu/components/
nls-3.4.0-bios/tanzu/components/configurations-persistentvolumeclaim.yaml
nls-3.4.0-bios/tanzu/components/logs-persistentvolumeclaim.yaml
nls-3.4.0-bios/tanzu/components/postgres-data-persistentvolumeclaim.yaml
nls-3.4.0-bios/tanzu/components/nls-si-0-service.yaml
nls-3.4.0-bios/tanzu/components/back-tier-networkpolicy.yaml
nls-3.4.0-bios/tanzu/components/postgres-nls-si-0-service.yaml
nls-3.4.0-bios/tanzu/components/rabbitmq-data-persistentvolumeclaim.yaml
nls-3.4.0-bios/tanzu/nls-si-0-deployment.yaml
nls-3.4.0-bios/tanzu/postgres-nls-si-0-deployment.yaml
nls-3.4.0-bios/openshift/
nls-3.4.0-bios/openshift/components/
nls-3.4.0-bios/openshift/components/pvc/
nls-3.4.0-bios/openshift/components/pvc/configurations-persistentvolumeclaim.yaml
nls-3.4.0-bios/openshift/components/pvc/logs-persistentvolumeclaim.yaml
nls-3.4.0-bios/openshift/components/pvc/postgres-data-persistentvolumeclaim.yaml
nls-3.4.0-bios/openshift/components/pvc/rabbitmq-data-persistentvolumeclaim.yaml
nls-3.4.0-bios/openshift/components/pv/
nls-3.4.0-bios/openshift/components/pv/postgres-data-persistent-volume.yaml
nls-3.4.0-bios/openshift/components/pv/rabbitmq-data-persistent-volume.yaml
nls-3.4.0-bios/openshift/components/pv/configurations-persistent-volume.yaml
nls-3.4.0-bios/openshift/components/pv/logs-persistent-volume.yaml
nls-3.4.0-bios/openshift/components/nls-si-0-service.yaml
nls-3.4.0-bios/openshift/components/back-tier-networkpolicy.yaml
nls-3.4.0-bios/openshift/components/postgres-nls-si-0-service.yaml
nls-3.4.0-bios/openshift/nls-si-0-deployment.yaml
nls-3.4.0-bios/openshift/postgres-nls-si-0-deployment.yaml
nls-3.4.0-bios/kubernetes/
nls-3.4.0-bios/kubernetes/components/
nls-3.4.0-bios/kubernetes/components/pvc/
nls-3.4.0-bios/kubernetes/components/pvc/configurations-persistentvolumeclaim.yaml
nls-3.4.0-bios/kubernetes/components/pvc/logs-persistentvolumeclaim.yaml
nls-3.4.0-bios/kubernetes/components/pvc/postgres-data-persistentvolumeclaim.yaml
nls-3.4.0-bios/kubernetes/components/pvc/rabbitmq-data-persistentvolumeclaim.yaml
nls-3.4.0-bios/kubernetes/components/pv/
nls-3.4.0-bios/kubernetes/components/pv/postgres-data-persistent-volume.yaml
nls-3.4.0-bios/kubernetes/components/pv/rabbitmq-data-persistent-volume.yaml
nls-3.4.0-bios/kubernetes/components/pv/configurations-persistent-volume.yaml
nls-3.4.0-bios/kubernetes/components/pv/logs-persistent-volume.yaml
nls-3.4.0-bios/kubernetes/components/nls-si-0-service.yaml
nls-3.4.0-bios/kubernetes/components/back-tier-networkpolicy.yaml
nls-3.4.0-bios/kubernetes/components/postgres-nls-si-0-service.yaml
nls-3.4.0-bios/kubernetes/nls-si-0-deployment.yaml
nls-3.4.0-bios/kubernetes/postgres-nls-si-0-deployment.yaml
nls-3.4.0-bios/VERSION
nls-3.4.0-bios/podman/
nls-3.4.0-bios/podman/postgres-nls-si-0-deployment/
nls-3.4.0-bios/podman/postgres-nls-si-0-deployment/compose.yml
nls-3.4.0-bios/podman/nls-si-0-deployment/
nls-3.4.0-bios/podman/nls-si-0-deployment/compose.yml
nls-3.4.0-bios/docker/
nls-3.4.0-bios/docker/docker-compose.yml
nls-3.4.0-bios/upgrade/
nls-3.4.0-bios/upgrade/confirm_dls_upgrade.sh
nls-3.4.0-bios/upgrade/upgrade_dls_containers.sh
nls-3.4.0-bios/upgrade/upgradeContainer.service
nls-3.4.0-bios/upgrade/applianceOperations.service
nls-3.4.0-bios/upgrade/clean_dls_upgrade.sh
nls-3.4.0-bios/upgrade/applianceOperations.sh
nls-3.4.0-bios/upgrade/docker-compose-upgrade.yml
nls-3.4.0-bios/upgrade/docker-compose.yml
nls-3.4.0-bios/upgrade/applicationStartup.sh
nls-3.4.0-bios/upgrade/reset_dls_upgrade.sh
nls-3.4.0-bios/dls_appliance_3.4.0.tar.gz
nls-3.4.0-bios/dls_upgrade_3.4.0.tar.gz
```

<sub>También en: [English](/details/d8f3f0_NLS_License_Server_(DLS)_3.4_for_Container_Platforms_and_In-Place_Upgrades.md) · [简体中文](/i18n/zh-CN/details/d8f3f0_NLS_License_Server_(DLS)_3.4_for_Container_Platforms_and_In-Place_Upgrades.md) · [Français](/i18n/fr/details/d8f3f0_NLS_License_Server_(DLS)_3.4_for_Container_Platforms_and_In-Place_Upgrades.md) · [Русский](/i18n/ru/details/d8f3f0_NLS_License_Server_(DLS)_3.4_for_Container_Platforms_and_In-Place_Upgrades.md)</sub>
