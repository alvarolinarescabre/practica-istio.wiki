# ¡Bienvenidos a la Práctica de Istio mTLS!

Práctica completa para configurar y verificar mTLS (mutual TLS) en Istio.

-----

## 🔒 Práctica: Configuración de mTLS Estricto en Istio

Esta práctica te guiará desde la instalación de Istio en Minikube hasta el despliegue de aplicaciones de ejemplo y laS aplicación y verificación de mTLS en modo `STRICT`.

### 🚗 Prerrequisitos

Antes de comenzar, asegúrate de tener lo siguiente en tu entorno Windows 11:

1.  **WSL2 con Ubuntu:** Tu terminal principal será la de Ubuntu dentro de WSL2.
2.  **Minikube:** Instalado y funcional dentro de WSL2.
3.  **kubectl:** Instalado y configurado para comunicarse con tu clúster.
4.  **Docker Desktop (opcional pero recomendado):** Configurado para usar el backend de WSL2.

-----

### Paso 1: Iniciar tu Clúster de Minikube

Iniciaremos Minikube asignándole suficientes recursos, ya que Istio es intensivo.

1.  Abre tu terminal de Ubuntu en WSL2.

2.  Inicia Minikube:

    ```bash
    minikube start --memory=8192 --cpus=4
    ```

3.  Verifica que `kubectl` está apuntando al clúster de Minikube:

    ```bash
    kubectl config current-context
    # Debería mostrar 'minikube'
    ```

-----

### Paso 2: Descargar e Instalar Istio

Usaremos `istioctl`, la herramienta de línea de comandos de Istio, para instalarlo.

1.  Descarga la última versión de Istio:

    ```bash
    curl -L https://istio.io/downloadIstio | sh -
    ```

2.  Esto creará una carpeta (por ejemplo, `istio-1.2X.X`). Entra en ella:

    ```bash
    # Reemplaza 'istio-1.2X.X' por el nombre de la carpeta descargada
    cd istio-1.2X.X 
    ```

3.  Añade `istioctl` a tu variable `PATH` (solo para esta sesión):

    ```bash
    export PATH=$PWD/bin:$PATH
    ```

4.  Instala Istio usando el perfil `demo`. Este perfil es excelente para prácticas, ya que incluye herramientas de visibilidad como Kiali, Jaeger y Grafana.

    ```bash
    istioctl install --set profile=demo -y
    ```

5.  Verifica que los componentes de Istio se estén ejecutando en el namespace `istio-system`:

    ```bash
    kubectl get pods -n istio-system
    ```

    Espera a que todos los pods (como `istiod`, `istio-ingressgateway`, etc.) estén en estado `Running`.

-----

### Paso 3: Desplegar Aplicaciones de Ejemplo

Para probar mTLS, necesitamos al menos dos servicios que se comuniquen entre sí.

1.  **Habilitar la Inyección Automática de Sidecars:**
    Istio funciona inyectando un "sidecar" (un proxy) en tus pods. Le diremos a Istio que haga esto automáticamente en el namespace `default`.

    ```bash
    kubectl label namespace default istio-injection=enabled
    ```

2.  **Desplegar `httpbin` y `sleep`:**
    Usaremos las aplicaciones de ejemplo `httpbin` (un servidor) y `sleep` (un cliente) que vienen con Istio.

    ```bash
    # Desde la carpeta de Istio (istio-1.2X.X)
    kubectl apply -f samples/httpbin/httpbin.yaml
    kubectl apply -f samples/sleep/sleep.yaml
    ```

3.  **Verificar los Pods:**
    Espera a que ambos pods estén listos. Verás que tienen **2/2** contenedores (la aplicación + el sidecar de Istio).

    ```bash
    kubectl get pods
    # SALIDA ESPERADA (similar a esto):
    # NAME                      READY   STATUS    RESTARTS   AGE
    # httpbin-f886f788f-j7kvd   2/2     Running   0          1m
    # sleep-776b88b7b7-5p64z    2/2     Running   0          1m
    ```

    Si ves `2/2`, ¡la inyección del sidecar fue exitosa\!

-----

### Paso 4: Verificar la Comunicación (mTLS Permisivo)

Por defecto, el perfil `demo` de Istio instala mTLS en modo `PERMISSIVE`. Esto significa que el tráfico *dentro* de la malla (con sidecar) usará mTLS, pero también se acepta tráfico en texto plano (sin mTLS).

1.  Vamos a hacer una llamada desde `sleep` (cliente) a `httpbin` (servidor):

    ```bash
    kubectl exec deploy/sleep -- curl http://httpbin.default:8000/ip
    ```

2.  Deberías obtener una respuesta JSON exitosa, mostrando el IP del pod `sleep`. Esto confirma que la comunicación básica funciona.

-----

### Paso 5: Forzar mTLS Estricto (STRICT)

Ahora, vamos a forzar a que *todo* el tráfico dentro del namespace `default` **deba** usar mTLS. Cualquier tráfico en texto plano será rechazado.

1.  Crea un archivo llamado `mtls-strict.yaml` con el siguiente contenido. Puedes usar `nano mtls-strict.yaml` o `vim mtls-strict.yaml`:

    ```yaml
    apiVersion: security.istio.io/v1beta1
    kind: PeerAuthentication
    metadata:
      name: default
      namespace: default
    spec:
      mtls:
        mode: STRICT
    ```

2.  Aplica esta política:

    ```bash
    kubectl apply -f mtls-strict.yaml
    ```

    Esta política `PeerAuthentication` le dice a todos los workloads en el namespace `default` que solo acepten conexiones que vengan cifradas con mTLS.

-----

### Paso 6: Verificar que mTLS Estricto está Activo

¿Cómo sabemos que realmente está funcionando? Tenemos tres métodos de verificación.

#### Verificación 1: La comunicación (cifrada) sigue funcionando

Si `sleep` (que tiene un sidecar) llama a `httpbin` (que también tiene uno), ambos negociarán mTLS automáticamente. La comunicación debería seguir funcionando.

```bash
kubectl exec deploy/sleep -- curl http://httpbin.default:8000/ip
```

Deberías seguir recibiendo una respuesta JSON exitosa. ¡Esto es bueno\! Significa que el tráfico válido (malla-a-malla) está siendo cifrado y permitido.

#### Verificación 2: Comprobar la identidad del cliente (Línea de Comandos)

Esta es la prueba definitiva. Vamos a pedirle a `httpbin` que nos muestre las cabeceras que recibe. El sidecar de `httpbin` solo añadirá la cabecera `X-Forwarded-Client-Cert` si el cliente (`sleep`) presentó un certificado mTLS válido.

1.  Ejecuta este comando:

    ```bash
    kubectl exec deploy/sleep -- curl http://httpbin.default:8000/headers
    ```

2.  Busca en la respuesta JSON la cabecera **`X-Forwarded-Client-Cert`**.

    ```json
    {
      "headers": {
        // ... otras cabeceras ...
        "X-Forwarded-Client-Cert": "By=spiffe://cluster.local/ns/default/sa/sleep;Hash=...;Subject=...;URI=spiffe://cluster.local/ns/default/sa/httpbin"
        // ... más cabeceras ...
      }
    }
    ```

    Si ves esa cabecera, **has verificado exitosamente que mTLS está activo**. `httpbin` recibió un certificado del cliente `sleep`, validado por Istio.

#### Verificación 3: Romper la comunicación (La prueba de fuego)

Ahora demostraremos que el modo `STRICT` realmente *rechaza* el tráfico no cifrado.

1.  Crearemos un namespace nuevo *sin* inyección de Istio:

    ```bash
    kubectl create namespace legacy
    ```

2.  Desplegaremos un pod simple de `curl` en este namespace `legacy`. Este pod **no tendrá un sidecar de Istio**.

    ```bash
    # Usamos kubectl run (aunque obsoleto, es rápido para esto)
    kubectl run test-curl --image=curlimages/curl -n legacy -- sleep 3600
    ```

3.  Espera a que el pod `test-curl` esté corriendo: `kubectl get pods -n legacy`.

4.  Ahora, intenta llamar a `httpbin` (en `default`) desde este nuevo pod (en `legacy`):

    ```bash
    kubectl exec deploy/test-curl -n legacy -- curl -v http://httpbin.default:8000/ip
    ```

5.  La conexión **fallará**. Después de unos segundos, verás un error de timeout o, más probablemente, un `Connection reset by peer`.

    ```
    * Trying 10.101.124.16:8000...
    * Connected to httpbin.default (10.101.124.16) port 8000 (#0)
    > GET /ip HTTP/1.1
    > Host: httpbin.default:8000
    > User-Agent: curl/7.88.1
    > Accept: */*
    >
    * recv_response: Connection reset by peer
    * Closing connection 0
    curl: (56) recv_response: Connection reset by peer
    ```

    Esto sucede porque el pod `httpbin` (debido a la política `STRICT`) requiere un certificado mTLS, pero `test-curl` (sin sidecar) está intentando conectarse con texto plano (HTTP). El sidecar de `httpbin` ve la conexión no cifrada y la rechaza inmediatamente.

#### Verificación 4: Visual con Kiali (Lo mejor)

0. Instalar **kiali** y sus dependencias:

```bash
kubectl apply -f samples/addons/prometheus.yaml
kubectl apply -f samples/addons/kiali.yaml
kubectl apply -f samples/addons/jaeger.yaml
kubectl apply -f samples/addons/grafana.yaml
```

1.  Abre el dashboard de Kiali. Kiali se instaló con el perfil `demo`.

    ```bash
    istioctl dashboard kiali
    ```

2.  Esto abrirá Kiali en tu navegador.

3.  En el menú de la izquierda, ve a **Graph**.

4.  Asegúrate de seleccionar el namespace `default` en el menú superior.

5.  Deberías ver el tráfico fluyendo desde `sleep` hacia `httpbin`.

6.  En la parte superior del gráfico, activa la opción "Display" y asegúrate de que **"Traffic Animation"** y **"Security"** estén marcados.

7.  Verás un **icono de candado (🔒)** en la flecha de tráfico entre `sleep` y `httpbin`.

8.  Pasa el ratón sobre el candado. Kiali te confirmará que el tráfico es **"mTLS (mutual TLS)"**. Esta es la confirmación visual más clara.