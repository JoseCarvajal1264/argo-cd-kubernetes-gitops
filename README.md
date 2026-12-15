# Despliegue GitOps con Kubernetes y Argo CD

Ejemplo autocontenido de una aplicación web NGINX administrada con GitOps. Los
manifiestos de Kubernetes están en `k8s/` y la definición de Argo CD está en
`argocd/application.yml`.

## Arquitectura

- `Deployment`: dos réplicas iniciales de NGINX, con requests y limits de CPU y
  memoria.
- `Service`: `NodePort` en el puerto `30081`, asociado a los pods por etiquetas.
- `HorizontalPodAutoscaler`: entre 2 y 5 réplicas, con objetivo de CPU del 50%.
- `Application` de Argo CD: observa `k8s/` en la rama predeterminada y sincroniza
  automáticamente; también poda recursos eliminados y corrige cambios manuales.
- Argo CD ignora `Deployment.spec.replicas` para que su autocorrección no compita
  con el HPA. El manifiesto declara el valor inicial de dos réplicas; después, el
  HPA administra ese campo dentro de los límites configurados.

## Requisitos

- Clúster Kubernetes accesible mediante `kubectl`.
- Metrics Server instalado y operativo para que el HPA pueda leer métricas.
- Argo CD instalado en el clúster.
- Repositorio Git remoto accesible desde Argo CD.

Los recursos de CPU de la aplicación son necesarios para calcular el porcentaje
de utilización del HPA. En un clúster local, confirma que `kubectl top pods` y
`kubectl top nodes` responden antes de verificar el escalado.

En Docker Desktop, la prueba local requirió iniciar Metrics Server con
`--kubelet-insecure-tls` debido al certificado del kubelet. Esa opción desactiva
la validación del certificado; úsala solo en un clúster local de demostración,
nunca como configuración de producción.

## Instalación

1. Publica este proyecto en un repositorio Git y ajusta `spec.source.repoURL` en
   `argocd/application.yml` si el repositorio tiene otra URL.
2. Conecta `kubectl` al clúster deseado e instala Argo CD y Metrics Server si aún
   no existen.
3. Crea la aplicación de Argo CD:

   ```powershell
   kubectl apply -f argocd/application.yml
   ```

   Si modificas la definición de la propia Application, vuelve a aplicar este
   archivo; Argo CD observa la ruta `k8s/`, no `argocd/`.
4. Comprueba en Argo CD que la aplicación esté `Healthy` y `Synced`. Los cambios
   posteriores en `k8s/` se detectan y sincronizan automáticamente.
5. Accede a `http://<IP-de-un-nodo>:30081`. En Docker Desktop normalmente se
   puede probar `http://localhost:30081`.

Para comprobar el estado de los recursos:

```powershell
kubectl -n pawtential-demo get deployment,service,hpa,pods
kubectl -n pawtential-demo describe hpa web
kubectl top pods -n pawtential-demo
```

La métrica y las decisiones de escalado pueden tardar unos minutos en aparecer.
El HPA no puede superar el máximo de cinco réplicas y no reducirá el Deployment
por debajo de dos.

## Verificación de sincronización GitOps

1. Cambia un valor de `k8s/` y publica el commit.
2. Observa en Argo CD la transición de estado y la sincronización automática.
3. Para comprobar `selfHeal`, cambia temporalmente el número de réplicas con
   `kubectl scale`; Argo CD corrige los demás campos administrados desde Git,
   mientras que el HPA conserva el control de las réplicas.

No uses `kubectl apply` directamente sobre los recursos de la aplicación después
del bootstrap: Git debe permanecer como fuente de verdad.

## Prueba de escalado

Con Metrics Server funcionando, genera solicitudes HTTP sostenidas contra el
servicio desde una máquina que pueda acceder a `localhost:30081`; por ejemplo,
con una herramienta de carga como `hey`. Observa `kubectl get hpa -n
pawtential-demo -w` y los pods. La disponibilidad de CPU en el clúster y la carga
necesaria para escalar dependen del entorno; no se garantiza que una petición
breve provoque una réplica adicional.

## Informe y evidencias

El informe está en [`INFORME.md`](INFORME.md). Incluye los resultados observados
en el clúster local y las capturas que se agreguen durante la validación.
