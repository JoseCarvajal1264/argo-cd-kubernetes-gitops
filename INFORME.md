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

El entorno disponible durante la preparación fue el clúster local `docker-desktop`
(Kubernetes 1.32.2, nodo en estado `Ready`). En la inspección inicial no estaban
instalados Metrics Server ni Argo CD. Por ello, las comprobaciones de HPA,
sincronización de Argo CD y acceso HTTP requieren instalar estos componentes y
publicar primero el repositorio.

Agrega aquí capturas de pantalla tomadas después de completar esas
comprobaciones:

1. Argo CD mostrando `gitops-web` en estado `Healthy` y `Synced`.
2. Terminal o consola mostrando `kubectl get deployment,service,hpa,pods -n
   pawtential-demo` y el HPA con objetivo de CPU.
3. Navegador mostrando la página accesible en `http://localhost:30081`.
4. Evidencia del HPA después de generar carga, con más de dos pods listos (si la
   capacidad del clúster permite escalar).
5. Historial Git/Argo CD que muestre un cambio en el repositorio sincronizado.

No se incluyen capturas simuladas: deben corresponder a una ejecución real del
clúster y del repositorio publicado.

## Conclusión

Los manifiestos expresan el estado deseado y Argo CD queda configurado para
conciliarlo con Kubernetes automáticamente. El HPA necesita Metrics Server y
métricas de CPU disponibles; el acceso por NodePort necesita conectividad al
nodo y al puerto 30080.
