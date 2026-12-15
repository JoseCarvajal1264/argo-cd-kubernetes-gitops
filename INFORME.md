# Informe: despliegue GitOps con Argo CD

## Objetivo

Desplegar una aplicación web en Kubernetes desde manifiestos versionados en Git,
con sincronización automática en Argo CD y escalado horizontal basado en CPU.

## Recursos implementados

| Recurso | Configuración |
| --- | --- |
| Deployment `web` | 2 réplicas iniciales; imagen NGINX; puerto HTTP 80; requests de CPU `100m` y memoria `64Mi`; limits de CPU `500m` y memoria `128Mi`. |
| Service `web` | Tipo `NodePort`; puerto 80 hacia el puerto HTTP de los pods; NodePort 30081. |
| HPA `web` | Mínimo 2, máximo 5; utilización objetivo de CPU 50%; escala el Deployment `web`. |
| Argo CD `Application` `gitops-web` | Rama `HEAD`, ruta `k8s`, sincronización automática, poda y autocorrección habilitadas; ignora `/spec/replicas` para permitir el control del HPA. |

## Evidencias de ejecución

Repositorio público: https://github.com/JoseCarvajal1264/argo-cd-kubernetes-gitops

Validación ejecutada en el clúster local `docker-desktop` (Kubernetes 1.32.2,
nodo `Ready`):

- Metrics Server 0.9.1 operativo; `kubectl top nodes` y `kubectl top pods`
  devolvieron métricas.
- Argo CD `gitops-web`: `Synced` y `Healthy`, en la revisión
  `25559c4f4e915d7d3dabae84d0cc6590a4e97059`. Un segundo commit cambió la
  configuración de reconciliación y Argo CD detectó y sincronizó esa revisión.
- `Deployment/web`: escaló desde 2 hasta 5 pods listos durante una prueba
  temporal de CPU; el HPA registró escalados a 4 y 5 réplicas. Al retirar la
  carga y completar el período de estabilización, el HPA redujo el Deployment
  nuevamente a 2 pods listos.
- HPA: `Deployment/web`, objetivo de CPU 50%, mínimo 2 y máximo 5; con Metrics
  Server disponible reportó métricas válidas.
- Service: `NodePort` 30081. Una solicitud a `http://localhost:30081` respondió
  HTTP 200 con la página predeterminada de NGINX.

En este clúster Docker Desktop fue necesario iniciar Metrics Server con
`--kubelet-insecure-tls` para aceptar el certificado del kubelet local. No uses
esa opción en producción.

### Capturas

![Repositorio público en GitHub](evidencias/01-repositorio.png)

![Aplicación web accesible por NodePort](evidencias/02-aplicacion.png)

## Conclusión

Los manifiestos expresan el estado deseado y Argo CD queda configurado para
conciliarlo con Kubernetes automáticamente. El HPA necesita Metrics Server y
métricas de CPU disponibles; el acceso por NodePort necesita conectividad al
nodo y al puerto 30080.
