# ¡Bienvenidos a la Prácticas de Istio!

-----

# 🚀 Nivel Básico: Fundamentos y Observabilidad

## Práctica 1: Instalación de Istio

**Nivel:** Básico

**Objetivo:** Instalar Istio en un clúster de Kubernetes usando `istioctl` y el perfil `demo`, que incluye herramientas de observabilidad.

**Componentes de Istio:** `istioctl`, `IstioOperator`

-----

### 1. Requisitos Previos

  * Un clúster de Kubernetes (ej. Minikube) funcional.
  * `kubectl` configurado para apuntar a tu clúster.
  * `curl` para descargar los archivos.

-----

**Solución:**
<details>
<summary><b>Solución</b></summary>

#### Paso 2.1: Descargar Istio

Usamos `curl` para descargar el script de instalación oficial, que a su vez descarga los binarios de Istio para tu sistema operativo.

```bash
# Descarga la última versión de Istio
curl -L https://istio.io/downloadIstio | sh -
```

#### Paso 2.2: Entrar al Directorio y Configurar el PATH

La descarga crea una carpeta (ej. `istio-1.2X.X`).

```bash
# Reemplaza con la carpeta que se descargó
cd istio-1.2X.X

# Añade 'istioctl' a tu PATH (solo para esta sesión)
export PATH=$PWD/bin:$PATH
```

#### Paso 2.3: Instalar Istio con el Perfil 'demo'

El perfil `demo` es ideal para prácticas, ya que instala el núcleo de Istio y también los componentes de telemetría (Kiali, Jaeger, etc.).

```bash
# El flag -y confirma automáticamente
istioctl install --set profile=demo -y
```

-----

### 3\. Verificación

#### Paso 3.1: Comprobar los Pods de Istio

Usa `kubectl` para ver los pods en el namespace `istio-system`.

```bash
# Espera a que todos los pods estén en estado "Running"
kubectl get pods -n istio-system
```

Deberías ver `istiod`, `istio-ingressgateway` y `istio-egressgateway`.

```
NAME                                    READY   STATUS    RESTARTS   AGE
istio-egressgateway-69b8465445-gqqkg    1/1     Running   0          5m4s
istio-ingressgateway-7554995647-kpq8x   1/U     Running   0          5m4s
istiod-d468976dc-fcx4g                  1/1     Running   0          5m12s
```

*(Nota: Los addons como Kiali deben instalarse por separado; ver Práctica 4).*

</details>
-----

-----

## Práctica 2: Inyección de Sidecar

**Nivel:** Básico

**Objetivo:** Desplegar una aplicación de ejemplo y verificar que Istio inyecta automáticamente el sidecar proxy (Envoy).

**Componentes de Istio:** `Sidecar Injector` (parte de `istiod`)

-----

### 1. Requisitos Previos

  * Istio instalado (ver Práctica 1).

-----

**Solución:**
<details>
<summary><b>Solución</b></summary>

#### Paso 2.1: Habilitar la Inyección en un Namespace

Istio no inyecta sidecars en todos lados por defecto. Debes "opt-in" (incluir) un namespace etiquetándolo. Usaremos el namespace `default`.

```bash
# La etiqueta 'istio-injection=enabled' le dice a Istio
# que observe este namespace.
kubectl label namespace default istio-injection=enabled
```

#### Paso 2.2: Desplegar una Aplicación de Ejemplo

Usaremos `httpbin` de los ejemplos de Istio. Cuando `kubectl` envía este YAML al API server, el *Mutating Webhook* de Istio lo intercepta y "muta" el YAML para añadir el contenedor del sidecar.

```bash
# Asegúrate de estar en la carpeta de Istio (ej. istio-1.2X.X)
kubectl apply -f samples/httpbin/httpbin.yaml
```

-----

### 3. Verificación

#### Paso 3.1: Comprobar los Contenedores del Pod

Pídele a `kubectl` que muestre los pods en el namespace `default`.

```bash
kubectl get pods -n default
```

La columna `READY` es la clave. Deberías ver **`2/2`**.

  * El primer `2` es el contenedor de tu aplicación (`httpbin`).
  * El segundo `2` es el sidecar `istio-proxy` que se inyectó.

<!-- end list -->

```
NAME                       READY   STATUS    RESTARTS   AGE
httpbin-55cd96544b-j7kvd   2/2     Running   0          1m
```

</details>

-----

-----

## Práctica 3: Exponer un Servicio con un Ingress Gateway

**Nivel:** Básico

**Objetivo:** Aprender a exponer un servicio (ej. `httpbin`) fuera del clúster de Kubernetes usando un `Gateway` y un `VirtualService` de Istio.

**Componentes de Istio:** `Gateway`, `VirtualService`

-----

### 1. Requisitos Previos

  * Istio instalado (Práctica 1).
  * `httpbin` desplegado con sidecar (Práctica 2).

-----

**Solución:**
<details>
<summary><b>Solución</b></summary>

#### Paso 2.1: Crear el Gateway

El `Gateway` es el "abridor de puertos". Le dice a Istio que escuche en el puerto 80 en el Ingress Gateway y acepte cualquier host (`*`).

Crea un archivo `httpbin-gateway.yaml`:

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: Gateway
metadata:
  name: httpbin-gateway
spec:
  selector:
    istio: ingressgateway # Usa el Ingress Gateway por defecto de Istio
  servers:
  - port:
      number: 80
      name: http
      protocol: HTTP
    hosts:
    - "*" # Acepta tráfico para cualquier host
```

#### Paso 2.2: Crear el VirtualService

El `VirtualService` es el "enrutador". Le dice al `Gateway` qué hacer con el tráfico que llega. En este caso, enruta todo el tráfico (`/`) al servicio `httpbin` en el puerto 8000.

Crea un archivo `httpbin-virtualservice.yaml`:

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: httpbin-virtualservice
spec:
  hosts:
  - "*" # Se aplica a cualquier host que llegue al gateway
  gateways:
  - httpbin-gateway # Se enlaza al Gateway que creamos
  http:
  - match:
    - uri:
        prefix: / # Enruta cualquier ruta (ej. /ip, /headers)
    route:
    - destination:
        host: httpbin # Nombre del servicio de Kubernetes
        port:
          number: 8000 # Puerto del servicio httpbin
```

#### Paso 2.3: Aplicar los Recursos

```bash
kubectl apply -f httpbin-gateway.yaml
kubectl apply -f httpbin-virtualservice.yaml
```

-----

### 3. Verificación

#### Paso 3.1: Obtener la IP del Ingress Gateway

(Nota: En Minikube, necesitas ejecutar `minikube tunnel` en una terminal separada para que `EXTERNAL-IP` se asigne)

```bash
# Espera a que EXTERNAL-IP tenga un valor
kubectl -n istio-system get service istio-ingressgateway
```

Si usas Minikube sin `tunnel`, la IP es la IP de Minikube:

```bash
export INGRESS_HOST=$(minikube ip)
export INGRESS_PORT=$(kubectl -n istio-system get service istio-ingressgateway -o jsonpath='{.spec.ports[?(@.name=="http2")].nodePort}')
export GATEWAY_URL=$INGRESS_HOST:$INGRESS_PORT
```

Si usas `minikube tunnel` o un proveedor de nube:

```bash
export INGRESS_HOST=$(kubectl -n istio-system get service istio-ingressgateway -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
export GATEWAY_URL=$INGRESS_HOST
```

#### Paso 3.2: Probar la funcionalidad

Realiza una petición `curl` a una de las rutas de `httpbin` (ej. `/ip` o `/headers`).

```bash
# Deberías ver tu IP de origen
curl http://$GATEWAY_URL/ip

# Deberías ver las cabeceras, incluyendo las añadidas por Istio
curl http://$GATEWAY_URL/headers
```

Si obtienes una respuesta JSON de `httpbin`, la configuración es exitosa.

</details>

-----

## Práctica 4: Acceder a los Dashboards

**Nivel:** Básico

**Objetivo:** Instalar y acceder a las herramientas de observabilidad (Kiali, Jaeger, Grafana) que vienen con Istio.

**Componentes de Istio:** `istioctl dashboard`, Addons (Kiali, Jaeger, Grafana, Prometheus)

-----

### 1. Requisitos Previos

  * Istio instalado (Práctica 1).
  * Estar en el directorio de Istio (ej. `istio-1.2X.X`).

-----

**Solución:**
<details>
<summary><b>Solución</b></summary>

#### Paso 2.1: Instalar los Addons

El perfil `demo` ya no instala los addons por defecto. Debemos aplicarlos manualmente desde la carpeta de `samples`.

```bash
# Kiali necesita Prometheus para funcionar
kubectl apply -f samples/addons/prometheus.yaml
kubectl apply -f samples/addons/kiali.yaml

# Jaeger (Trazas) y Grafana (Métricas)
kubectl apply -f samples/addons/jaeger.yaml
kubectl apply -f samples/addons/grafana.yaml
```

#### Paso 2.2: Esperar a que los Addons se Inicien

Espera a que todos los pods nuevos estén en `Running` en `istio-system`.

```bash
# Observa el progreso (usa -w para "watch")
kubectl get pods -n istio-system -w
```

(Presiona `Ctrl+C` cuando veas `kiali-xxxx`, `jaeger-xxxx`, `grafana-xxxx` y `prometheus-xxxx` todos listos).

#### Paso 2.3: Usar `istioctl dashboard`

`istioctl` tiene un comando muy útil que crea un `port-forward` seguro y abre la herramienta correcta en tu navegador.

```bash
# Para Kiali (Visualización de la Malla)
istioctl dashboard kiali

# En otra terminal, para Jaeger (Trazas Distribuidas)
istioctl dashboard jaeger

# En otra terminal, para Grafana (Dashboards de Métricas)
istioctl dashboard grafana
```

-----

### 3\. Verificación

  * **Kiali:** Se abre tu navegador mostrando la UI de Kiali.
  * **Jaeger:** Se abre tu navegador mostrando la UI de Jaeger.
  * **Grafana:** Se abre tu navegador mostrando la UI de Grafana.

</details>

-----

## Práctica 5: Gráfico de Kiali (Generar Tráfico)

**Nivel:** Básico

**Objetivo:** Generar tráfico *dentro* de la malla y visualizarlo en Kiali para entender cómo Istio mapea las comunicaciones.

**Componentes de Istio:** `Kiali`

-----

### 1. Requisitos Previos

  * Istio instalado con addons (Práctica 4).
  * `httpbin` desplegado (Práctica 2).
  * Estar en el directorio de Istio (ej. `istio-1.2X.X`).

-----

**Solución:**
<details>
<summary><b>Solución</b></summary>

#### Paso 2.1: Desplegar un "Cliente"

Necesitamos otro pod *dentro* de la malla para llamar a `httpbin`. Usaremos la app `sleep` de los ejemplos.

```bash
# (Este pod también recibirá el sidecar 2/2)
kubectl apply -f samples/sleep/sleep.yaml
```

Verifica que esté corriendo: `kubectl get pod -l app=sleep` (debe estar `2/2`).

#### Paso 2.2: Abrir Kiali

Abre el dashboard de Kiali si no lo tienes ya.

```bash
istioctl dashboard kiali
```

#### Paso 2.3: Generar Tráfico

En una terminal, vamos a "entrar" al pod `sleep` y usar `curl` para llamar al servicio `httpbin`. Repite esto varias veces para que Kiali detecte el tráfico.

```bash
# Ejecuta este comando 5-10 veces
kubectl exec deploy/sleep -- curl http://httpbin.default:8000/ip
```

-----

### 3. Verificación

#### Paso 3.1: Observar el Gráfico de Kiali

1.  En la UI de Kiali que abriste, ve a la sección **Graph**.
2.  Asegúrate de seleccionar el namespace **default** en la parte superior.
3.  En el menú "Display", activa **"Traffic Animation"**.

Deberías ver un gráfico claro con una flecha animada que va desde `sleep` hasta `httpbin`, confirmando que Kiali ve el tráfico.

</details>

-----

## Práctica 6: mTLS Estricto

**Nivel:** Básico

**Objetivo:** Forzar a que toda la comunicación *dentro* del namespace `default` use mTLS (Mutual TLS), rechazando cualquier tráfico en texto plano.

**Componentes de Istio:** `PeerAuthentication`

-----

### 1. Requisitos Previos

  * Istio instalado (Práctica 1).
  * `httpbin` y `sleep` desplegados (Prácticas 2 y 5).

-----

**Solución:**
<details>
<summary><b>Solución</b></summary>

#### Paso 2.1: Verificar el mTLS Permisivo (por defecto)

La llamada de `sleep` a `httpbin` ya usa mTLS (porque ambos tienen sidecars):

```bash
kubectl exec deploy/sleep -- curl http://httpbin.default:8000/ip
# Funciona (esto es mTLS)
```

#### Paso 2.2: Crear la Política `STRICT`

Vamos a crear una política `PeerAuthentication` que se aplique a todo el namespace `default` y establezca el modo `STRICT`.

Crea el archivo `mtls-strict.yaml`:

```yaml
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default-strict
  namespace: default # Se aplica a todo el namespace
spec:
  mtls:
    mode: STRICT
```

#### Paso 2.3: Aplicar la Política

```bash
kubectl apply -f mtls-strict.yaml
```

-----

### 3. Verificación

#### Verificación 3.1: El tráfico válido (mTLS) sigue funcionando

La llamada de `sleep` a `httpbin` (de sidecar a sidecar) sigue funcionando.

```bash
kubectl exec deploy/sleep -- curl http://httpbin.default:8000/ip
# ... Sigue funcionando (¡bien!)
```

#### Verificación 3.2: Verificar las Cabeceras (Prueba definitiva)

Cuando un sidecar recibe una conexión mTLS, añade una cabecera `X-Forwarded-Client-Cert` a la petición.

```bash
kubectl exec deploy/sleep -- curl http://httpbin.default:8000/headers
```

Busca en la respuesta JSON. Verás una cabecera que prueba que el certificado del cliente (`sleep`) fue presentado al servidor (`httpbin`).

```json
{
  "headers": {
    // ...
    "X-Forwarded-Client-Cert": "By=spiffe://cluster.local/ns/default/sa/httpbin;Hash=...;Subject=...;URI=spiffe://cluster.local/ns/default/sa/sleep",
    // ...
  }
}
```

#### Verificación 3.3: El tráfico inválido (texto plano) falla

Crearemos un pod *sin sidecar* (en un namespace `legacy` sin inyección) e intentaremos llamar a `httpbin`.

```bash
# 1. Crear namespace sin inyección
kubectl create namespace legacy

# 2. Desplegar un pod curl simple (no tendrá sidecar)
kubectl run tmp-curl -n legacy --image=curlimages/curl -- sleep 3600

# 3. Esperar a que esté listo (debe ser 1/1)
kubectl get pod -n legacy --no-headers

# 4. Intentar la llamada (en texto plano)
kubectl exec deploy/tmp-curl -n legacy -- curl -v http://httpbin.default:8000/ip
```

La conexión **fallará** con un error `Connection reset by peer`, confirmando que el sidecar de `httpbin` rechazó el tráfico no cifrado.

</details>

-----

# 🛠 Nivel Intermedio: Control de Tráfico y Resiliencia

### Requisito Previo para el Nivel Intermedio

Antes de empezar esta sección, debes desplegar la aplicación `bookinfo` y su `Gateway`.

**En tu carpeta de Istio (`istio-1.2X.X`):**

```bash
# 1. Asegúrate de que el namespace 'default' tenga la inyección habilitada
kubectl label namespace default istio-injection=enabled --overwrite

# 2. Despliega la aplicación Bookinfo (todos los servicios y versiones)
kubectl apply -f samples/bookinfo/platform/kube/bookinfo.yaml

# 3. Despliega el Gateway y VirtualService por defecto
kubectl apply -f samples/bookinfo/networking/bookinfo-gateway.yaml

# 4. Verifica que todos los pods estén 2/2 (Running)
# (productpage, details-v1, ratings-v1, reviews-v1, reviews-v2, reviews-v3)
kubectl get pods

# 5. Obtén tu URL de acceso a Bookinfo (usar el método de la Práctica 3)
# Si usas Minikube sin 'tunnel':
export INGRESS_HOST=$(minikube ip)
export INGRESS_PORT=$(kubectl -n istio-system get service istio-ingressgateway -o jsonpath='{.spec.ports[?(@.name=="http2")].nodePort}')
export GATEWAY_URL=$INGRESS_HOST:$INGRESS_PORT

# Si usas 'minikube tunnel' o un proveedor de nube:
export INGRESS_HOST=$(kubectl -n istio-system get service istio-ingressgateway -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
export GATEWAY_URL=$INGRESS_HOST

# Tu URL de Bookinfo es:
echo "http://$GATEWAY_URL/productpage"
```

Visita esa URL. Al recargar, las "Reviews" cambiarán aleatoriamente (sin estrellas, negras, rojas). **Nuestro objetivo es controlar esto.**

-----

## Práctica 7: Enrutamiento por Ruta (Path)

**Nivel:** Intermedio

**Objetivo:** Modificar el `VirtualService` existente de `bookinfo` para enrutar explícitamente el tráfico basado en la ruta (path) del URL.

**Componentes de Istio:** `VirtualService`

-----

### 1. Requisitos Previos

  * Istio instalado (perfil `demo`).
  * Aplicación `bookinfo` desplegada y accesible (ver arriba).

-----

**Solución:**
<details>
<summary><b>Solución</b></summary>

#### Paso 2.1: Crear el VirtualService

Este YAML es casi idéntico al que ya se desplegó con `bookinfo-gateway.yaml`, pero lo aplicamos para asegurar que el tráfico para `/productpage` y `/static` se dirige al servicio `productpage`.

Crea el archivo `bookinfo-vs-productpage.yaml`:

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: bookinfo # Importante: el nombre 'bookinfo' coincide con el del gateway
spec:
  hosts:
  - "*" # Se aplica a cualquier host que entre por el gateway
  gateways:
  - bookinfo-gateway # Vinculado al gateway de bookinfo
  http:
  - match:
    - uri:
        exact: /productpage
    - uri:
        prefix: /static
    - uri:
        exact: /login
    - uri:
        exact: /logout
    - uri:
        prefix: /api/v1/products
    route:
    - destination:
        host: productpage
        port:
          number: 9080
```

#### Paso 2.2: Aplicar el Recurso

```bash
kubectl apply -f bookinfo-vs-productpage.yaml
```

-----

### 3. Verificación

#### Paso 3.1: Probar la Funcionalidad

Visita tu URL de Bookinfo (`http://$GATEWAY_URL/productpage`).

  * La página debe cargar correctamente.
  * Si intentas visitar una ruta diferente, como `http://$GATEWAY_URL/reviews` (que no está definida en este VS), fallará o dará un 404.

</details>

-----

## Práctica 8: Enrutamiento por Encabezado (Header)

**Nivel:** Intermedio

**Objetivo:** Controlar el enrutamiento de `bookinfo` basado en un encabezado HTTP. Enviaremos a un usuario específico (`jason`) a una versión específica (`v2`) del servicio `reviews`.

**Componentes de Istio:** `VirtualService`, `DestinationRule`

-----

### 1. Requisitos Previos

  * `bookinfo` desplegado y accesible.

-----

**Solución:**
<details>
<summary><b>Solución</b></summary>

#### Paso 2.1: Crear las DestinationRules

Istio necesita saber cómo encontrar las versiones `v1`, `v2` y `v3`. Usamos `DestinationRule` para definir "subsets" (subconjuntos) basados en las etiquetas de los pods.

Crea el archivo `bookinfo-destination-rules.yaml` (o usa el de los `samples`):

```yaml
# Este archivo ya existe en 'samples/bookinfo/networking/destination-rule-all.yaml'
# Lo aplicamos para asegurarnos de que los subsets (v1, v2, v3) están definidos.
kubectl apply -f samples/bookinfo/networking/destination-rule-all.yaml
```

#### Paso 2.2: Crear el VirtualService Basado en Header

Ahora, creamos un `VirtualService` para el servicio `reviews`.

1.  Si la petición HTTP tiene el encabezado `end-user` con el valor `jason`, enruta a `reviews:v2`.
2.  Si no, enruta (por defecto) a `reviews:v1`.

Crea el archivo `reviews-vs-jason.yaml`:

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: reviews # Se aplica al servicio 'reviews'
spec:
  hosts:
  - reviews # El host del servicio interno
  http:
  - match:
    - headers:
        end-user:
          exact: jason # Coincidencia del encabezado
    route:
    - destination:
        host: reviews
        subset: v2 # Enviar a v2 (estrellas negras)
  - route: # Ruta por defecto (si no hay coincidencia)
    - destination:
        host: reviews
        subset: v1 # Enviar a v1 (sin estrellas)
```

#### Paso 2.3: Aplicar el VirtualService

```bash
kubectl apply -f reviews-vs-jason.yaml
```

-----

### 3. Verificación

#### Paso 3.1: Probar como usuario anónimo

1.  Ve a tu URL `http://$GATEWAY_URL/productpage` en un navegador.
2.  Refresca la página varias veces.
3.  **Resultado:** Siempre deberías ver la versión **sin estrellas** (Reviews v1).

#### Paso 3.2: Probar como "jason"

1.  En la página de Bookinfo, haz clic en **"Sign in"**.
2.  Escribe `jason` como "Username" (no se necesita contraseña) y haz clic en "Login".
3.  **Resultado:** Siempre deberías ver la versión con **estrellas negras** (Reviews v2).

(Haz "Sign out" para las siguientes prácticas).

</details>

-----

## Práctica 9: Canary Release (Traffic Shifting)

**Nivel:** Intermedio

**Objetivo:** Realizar un despliegue canario (canary release) dividiendo el tráfico 90% a una versión estable (v1) y 10% a una nueva versión (v3).

**Componentes de Istio:** `VirtualService`, `DestinationRule`

-----

### 1. Requisitos Previos

  * `bookinfo` desplegado y accesible.
  * `DestinationRules` de la Práctica 8 aplicadas (para que Istio conozca `v1` y `v3`).

-----

**Solución:**
<details>
<summary><b>Solución</b></summary>

#### Paso 2.1: Crear el VirtualService de División de Tráfico

Vamos a crear un `VirtualService` para `reviews` que use el campo `weight` (peso) para dividir el tráfico.

Crea el archivo `reviews-vs-canary-90-10.yaml`:

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: reviews # Sobrescribe el VirtualService 'reviews' anterior
spec:
  hosts:
  - reviews
  http:
  - route:
    - destination:
        host: reviews
        subset: v1
      weight: 90 # 90% del tráfico
    - destination:
        host: reviews
        subset: v3
      weight: 10 # 10% del tráfico
```

#### Paso 2.2: Aplicar el VirtualService

```bash
kubectl apply -f reviews-vs-canary-90-10.yaml
```

-----

### 3. Verificación

#### Paso 3.1: Generar Tráfico

1.  Ve a `http://$GATEWAY_URL/productpage` (asegúrate de estar "Signed out").
2.  Refresca la página repetidamente (unas 10-20 veces).

#### Paso 3.2: Observar el Resultado

  * La mayoría de las veces (aprox. 90%), verás la versión **sin estrellas** (Reviews v1).
  * Ocasionalmente (aprox. 10%), verás la versión con **estrellas rojas** (Reviews v3).

#### Paso 3.3: Verificación con Kiali

1.  Abre Kiali: `istioctl dashboard kiali`
2.  Ve al "Graph" del namespace `default` y activa "Traffic Distribution".
3.  Verás que la flecha de `productpage` a `reviews` se divide, mostrando los porcentajes (ej. 90% a `v1` y 10% a `v3`).

</deatils>

-----

## Práctica 10: Inyección de Fallos (Delays)

**Nivel:** Intermedio

**Objetivo:** Inyectar un retraso (delay) artificial en la red para probar cómo reacciona la aplicación (ej. a timeouts).

**Componentes de Istio:** `VirtualService` (sección `fault`)

-----

### 1. Requisitos Previos

  * `bookinfo` desplegado y accesible.
  * `DestinationRules` aplicadas (Práctica 8).
  * Enrutamiento configurado: usaremos el enrutamiento de la Práctica 8 (todo a `v1` excepto `jason` a `v2`).


```bash
# Volvemos a aplicar el enrutamiento de 'jason' de la Práctica 8
kubectl apply -f reviews-vs-jason.yaml
```

-----

**Solución:**
<details>
<summary><b>Solución</b></summary>

#### Paso 2.1: Crear el VirtualService con Inyección de Retraso

Vamos a inyectar un retraso de 7 segundos en las llamadas al servicio `ratings`, pero **solo** para el usuario `jason` (que está viendo `reviews:v2`).

Crea el archivo `ratings-vs-delay.yaml`:

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: ratings
spec:
  hosts:
  - ratings
  http:
  - match:
    - headers:
        end-user:
          exact: jason # Solo para jason
    fault:
      delay:
        percentage:
          value: 100 # Aplicar al 100% de las peticiones de jason
        fixedDelay: 7s # Un retraso de 7 segundos
    route:
    - destination:
        host: ratings
        subset: v1
  - route: # Ruta por defecto para otros usuarios
    - destination:
        host: ratings
        subset: v1
```

#### Paso 2.2: Aplicar el VirtualService

```bash
kubectl apply -f ratings-vs-delay.yaml
```

-----

### 3\. Verificación

#### Paso 3.1: Probar como usuario anónimo

1.  Ve a `http://$GATEWAY_URL/productpage` (Signed out).
2.  Refresca la página.
3.  **Resultado:** La página carga instantáneamente (mostrando "Reviews v1").

#### Paso 3.2: Probar como "jason"

1.  Haz "Sign in" como `jason`.
2.  **Resultado:** La página tardará 7 segundos en cargar. Verás las "Reviews v2" (estrellas negras) y, después de los 7 segundos, aparecerán las estrellas (que vienen del servicio `ratings`).

</details>

-----

## Práctica 11: Inyección de Fallos (Aborts)

**Nivel:** Intermedio

**Objetivo:** Inyectar un error HTTP (un "abort") para simular fallos en un microservicio y probar la resiliencia del frontend.

**Componentes de Istio:** `VirtualService` (sección `fault`)

-----

### 1. Requisitos Previos

  * `bookinfo` desplegado y accesible.
  * `DestinationRules` aplicadas (Práctica 8).



```bash
# Limpiemos el retraso de la práctica anterior
kubectl delete virtualservice ratings
```

-----

### 2. Pasos (Solución)

#### Paso 2.1: Crear el VirtualService con Inyección de Abort

Vamos a hacer que el servicio `ratings` devuelva un error HTTP 503 (Servicio No Disponible) al 100% del tráfico.

Crea el archivo `ratings-vs-abort.yaml`:

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: ratings
spec:
  hosts:
  - ratings
  http:
  - fault:
      abort:
        percentage:
          value: 100 # Aplicar al 100% del tráfico
        httpStatus: 503 # Devolver un 503
    route:
    - destination:
        host: ratings
        subset: v1
```

#### Paso 2.2: Aplicar el VirtualService

```bash
kubectl apply -f ratings-vs-abort.yaml
```

-----

### 3. Verificación

#### Paso 3.1: Probar la Página

1.  Ve a `http://$GATEWAY_URL/productpage`. (No importa si estás logueado o no).
2.  Refresca la página.
3.  **Resultado:** La página carga rápido, pero muestra un error en la sección de "Ratings": **"Ratings service is currently unavailable"**.

</deatils>

-----

## Práctica 12: Configurar Timeouts

**Nivel:** Intermedio

**Objetivo:** Establecer un timeout (tiempo de espera) explícito para las llamadas a un servicio. Si el servicio no responde a tiempo, Istio cancela la petición.

**Componentes de Istio:** `VirtualService` (sección `timeout`)

-----

### 1. Requisitos Previos

  * `bookinfo` desplegado y accesible.
  * `DestinationRules` aplicadas (Práctica 8).


```bash
# Limpiemos la inyección de fallos anterior
kubectl delete virtualservice ratings
```

-----

### 2. Pasos (Solución)

#### Paso 2.1: Inyectar un Retraso (Setup)

Para probar un timeout, primero necesitamos un servicio que sea lento. Inyectaremos un retraso de 2 segundos en el servicio `reviews`.

Crea el archivo `reviews-vs-delay-2s.yaml`:

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: reviews-delay # Nombre temporal
spec:
  hosts:
  - reviews
  http:
  - fault:
      delay:
        percentage:
          value: 100
        fixedDelay: 2s # Un retraso de 2 segundos
    route:
    - destination:
        host: reviews
        subset: v1
```

```bash
kubectl apply -f reviews-vs-delay-2s.yaml
```

#### Paso 2.2: Crear el VirtualService con Timeout

Ahora, creamos un `VirtualService` que le dice a Istio que espere **solo 1 segundo** cuando llame a `reviews`.

Crea el archivo `reviews-vs-timeout.yaml`:

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: reviews # Sobrescribe el VirtualService de 'reviews'
spec:
  hosts:
  - reviews
  http:
  - route:
    - destination:
        host: reviews
        subset: v1
    timeout: 1s # Aplicamos un timeout de 1s
```

#### Paso 2.3: Aplicar el Timeout

```bash
kubectl apply -f reviews-vs-timeout.yaml
```

*(Nota: El `fault` (retraso) y el `timeout` están ahora en VirtualServices diferentes (`reviews-delay` y `reviews`). Istio los combina. El retraso de 2s se aplica, el timeout de 1s también, y el timeout "gana".)*

-----

### 3. Verificación

#### Paso 3.1: Probar la Página

1.  Ve a `http://$GATEWAY_URL/productpage`.
2.  Refresca la página.
3.  **Resultado:** La página `productpage` recibe un error de timeout (HTTP 504) de Istio y muestra: **"Sorry, product reviews are currently unavailable for this book."**

*(Limpieza: `kubectl delete virtualservice reviews-delay reviews`)*

</details>

-----

## Práctica 13: Configurar Retries (Reintentos)

**Nivel:** Intermedio

**Objetivo:** Configurar Istio para que reintente automáticamente las peticiones fallidas, haciendo la aplicación más resiliente a fallos intermitentes.

**Componentes de Istio:** `VirtualService` (sección `retries`)

-----

### 1. Requisitos Previos

  * `bookinfo` desplegado y accesible.
  * `DestinationRules` aplicadas (Práctica 8).

-----

**Solución:**
<details>
<summary><b>Solución</b></summary>

#### Paso 2.1: Inyectar un Fallo Intermitente (Setup)

Para probar los reintentos, haremos que `ratings` falle un 50% de las veces.

Crea el archivo `ratings-vs-abort-50.yaml`:

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: ratings-fault
spec:
  hosts:
  - ratings
  http:
  - fault:
      abort:
        percentage:
          value: 50 # Fallar la mitad de las veces
        httpStatus: 503
    route:
    - destination:
        host: ratings
        subset: v1
```

```bash
kubectl apply -f ratings-vs-abort-50.yaml
```

*Verificación rápida:* Si refrescas `productpage`, verás que las estrellas "Ratings" aparecen y desaparecen aleatoriamente.

#### Paso 2.2: Crear el VirtualService con Retries

Ahora, le diremos a Istio que cuando llame a `ratings`, si obtiene un error 503, debe reintentarlo 3 veces.

Crea el archivo `ratings-vs-retries.yaml`:

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: ratings
spec:
  hosts:
  - ratings
  http:
  - retries:
      attempts: 3 # Reintentar 3 veces
      perTryTimeout: 2s # Esperar 2s por intento
      retryOn: 503 # Solo reintentar si es un 503
    route:
    - destination:
        host: ratings
        subset: v1
```

#### Paso 2.3: Aplicar los Retries

```bash
kubectl apply -f ratings-vs-retries.yaml
```

-----

### 3. Verificación

#### Paso 3.1: Probar la Página

1.  Ve a `http://$GATEWAY_URL/productpage`.
2.  Refresca la página varias veces.
3.  **Resultado:** Aunque el servicio `ratings` sigue fallando el 50% de las veces, ahora **casi siempre verás las estrellas de Ratings**. Istio está ocultando la inestabilidad.

*(Limpieza: `kubectl delete virtualservice ratings-fault ratings`)*

</details>

-----

## Práctica 14: Circuit Breaking

**Nivel:** Intermedio

**Objetivo:** Configurar un `DestinationRule` para implementar un "Circuit Breaker". Esto protege los servicios de ser sobrecargados por peticiones a un pod que está fallando, expulsándolo (ejecting) del pool de balanceo de carga temporalmente.

**Componentes de Istio:** `DestinationRule` (sección `trafficPolicy.outlierDetection`)

-----

### 1. Requisitos Previos

  * `bookinfo` desplegado y accesible.
  * `DestinationRules` base aplicadas (Práctica 8).

-----

**Solución:**
<details>
<summary><b>Solución</b></summary>

#### Paso 2.1: Crear el Circuit Breaker (Outlier Detection)

Editaremos la `DestinationRule` del servicio `reviews`. Le diremos a los *clientes* (como `productpage`) que vigilen los pods de `reviews`.

Si un pod de `reviews` falla 1 vez consecutiva con un 5xx, el sidecar cliente debe "expulsarlo" del pool de balanceo durante 1 minuto. (Usamos 1 fallo para que sea fácil de probar).

Crea el archivo `reviews-dr-circuit-breaker.yaml`:

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
  name: reviews # Editamos la DR existente de 'reviews'
spec:
  host: reviews
  subsets:
  - name: v1
    labels:
      version: v1
  - name: v2
    labels:
      version: v2
  - name: v3
    labels:
      version: v3
  trafficPolicy:
    outlierDetection:
      consecutive5xxErrors: 1 # Si falla 1 vez...
      interval: 1s # ...en un intervalo de 1s...
      baseEjectionTime: 1m # ...expulsar el pod por 1 minuto.
```

#### Paso 2.2: Aplicar el Circuit Breaker

```bash
kubectl apply -f reviews-dr-circuit-breaker.yaml
```

-----

### 3. Verificación

#### Paso 3.1: Verificar Estadísticas de Envoy

Esta práctica es difícil de verificar visualmente. Usaremos `istioctl` para ver si Envoy ha detectado la expulsión (outlier detection).

1.  Obtén el pod `productpage` (el *cliente* que aplica el circuit breaker):
    ```bash
    export PRODUCTPAGE_POD=$(kubectl get pods -l app=productpage -o jsonpath='{.items[0].metadata.name}')
    ```
2.  Pide las estadísticas de `outlier detection` del sidecar de `productpage` para el clúster `reviews`:
    ```bash
    istioctl proxy-stats clusters $PRODUCTPAGE_POD --cluster reviews.default.svc.cluster.local | grep outlier
    ```
3.  **Resultado:** Inicialmente, los contadores de expulsión (`outlier.ejections_total`) estarán en 0. Si inyectas fallos en `reviews` (Práctica 11) y generas carga, al volver a ejecutar este comando verás el contador incrementado.

*(Limpieza: Vuelve a aplicar las `DestinationRules` normales: `kubectl apply -f samples/bookinfo/networking/destination-rule-all.yaml`)*

</details>

-----

## Práctica 15: Política de Autorización (Deny All)

**Nivel:** Intermedio

**Objetivo:** Implementar una política de seguridad "Zero Trust" (confianza cero) básica, denegando por defecto todo el tráfico a un servicio.

**Componentes de Istio:** `AuthorizationPolicy`

-----

### 1. Requisitos Previos

  * `bookinfo` desplegado y accesible.
  * (Limpia cualquier `VirtualService` de prácticas anteriores).

-----

**Solución:**
<details>
<summary><b>Solución</b></summary>

#### Paso 2.1: Crear la Política Deny-All

Vamos a denegar todo el tráfico en el namespace `default`. Una política con un selector vacío se aplica a todo en el namespace. Si no tiene reglas `ALLOW`, deniega todo.

Crea el archivo `deny-all-default.yaml`:

```yaml
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: deny-all
  namespace: default
spec:
  {} # Una regla vacía en un namespace deniega todo en ese namespace
```

#### Paso 2.2: Aplicar la Política

```bash
kubectl apply -f deny-all-default.yaml
```

-----

### 3. Verificación

#### Paso 3.1: Probar la Página

1.  Ve a `http://$GATEWAY_URL/productpage`.
2.  Refresca la página.
3.  **Resultado:** Recibirás un error **`RBAC: access denied`** (Acceso denegado).

</details>

-----

## Práctica 16: Política de Autorización (Allow Specific)

**Nivel:** Intermedio

**Objetivo:** Después de denegar todo (Práctica 15), abrir explícitamente el tráfico necesario (ej. permitir que el Ingress Gateway llame a `productpage`).

**Componentes de Istio:** `AuthorizationPolicy`

-----

### 1. Requisitos Previos

  * La política `deny-all-default.yaml` de la Práctica 15 debe estar aplicada.
  * mTLS en modo `PERMISSIVE` o `STRICT`.

-----

**Solución:**
<details>
<summary><b>Solución</b></summary>

#### Paso 2.1: Crear la Política de Permiso (Allow)

Vamos a permitir explícitamente que el `istio-ingressgateway` (que usa una Service Account en `istio-system`) llame a `productpage`.

Crea el archivo `allow-ingress-to-productpage.yaml`:

```yaml
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: allow-ingress-to-productpage
  namespace: default
spec:
  selector:
    matchLabels:
      app: productpage # Aplicar esta política SOLO a 'productpage'
  action: ALLOW
  rules:
  - from:
    - source:
        # El 'principal' es la identidad mTLS del Ingress Gateway
        principals: ["cluster.local/ns/istio-system/sa/istio-ingressgateway-service-account"]
    to:
    - operation:
        methods: ["GET"]
```

#### Paso 2.2: Aplicar la Política

```bash
kubectl apply -f allow-ingress-to-productpage.yaml
```

-----

### 3. Verificación

#### Paso 3.1: Probar la Página

1.  (Asegúrate de que `deny-all` sigue activo).
2.  Ve a `http://$GATEWAY_URL/productpage`.
3.  **Resultado:** La página `productpage` (el HTML) debería cargar ahora. Sin embargo, las secciones "Details" y "Reviews" fallarán (mostrarán "error fetching..."), porque `productpage` *aún* no tiene permiso para llamarlas (bloqueado por `deny-all`).

*(Limpieza: `kubectl delete authorizationpolicy --all -n default`)*

</details>

-----

# 🧠 Nivel Avanzado: Malla Externa y Seguridad

### Requisito Previo para el Nivel Avanzado

  * Istio instalado (perfil `demo`).
  * Namespace `default` con inyección habilitada.
  * El pod `sleep` desplegado (Práctica 5):
    ```bash
    kubectl apply -f samples/sleep/sleep.yaml
    ```
  * La aplicación `bookinfo` desplegada (Prácticas Intermedias).
  * Limpia cualquier política o `VirtualService` de las prácticas anteriores:
    ```bash
    kubectl delete authorizationpolicy --all -n default
    kubectl delete virtualservice --all -n default
    kubectl delete destinationrule --all -n default

    # Vuelve a aplicar las DestinationRules y Gateways base
    kubectl apply -f samples/bookinfo/networking/destination-rule-all.yaml
    kubectl apply -f samples/bookinfo/networking/bookinfo-gateway.yaml
    ```

-----

## Práctica 17: Controlar el Tráfico de Salida (Egress Gateway)

**Nivel:** Avanzado

**Objetivo:** Forzar a que todo el tráfico saliente de la malla (ej. a `httpbin.org`) pase a través del `istio-egressgateway` en lugar de salir directamente del pod.

**Componentes de Istio:** `Gateway` (Egress), `ServiceEntry`, `VirtualService`, `DestinationRule`

-----

### 1. Requisitos Previos

  * Istio instalado y `sleep` pod corriendo.
  * Verifica que el tráfico sale directamente:
    ```bash
    kubectl exec deploy/sleep -- curl -sL -o /dev/null -w "%{http_code}\n" http://httpbin.org/headers
    # Debería devolver 200
    ```

-----

**Solución:**
<details>
<summary><b>Solución</b></summary>

#### Paso 2.1: Crear un ServiceEntry

Registramos `httpbin.org` en la malla.

Crea el archivo `se-httpbin.yaml`:

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: ServiceEntry
metadata:
  name: httpbin-org
spec:
  hosts:
  - httpbin.org
  ports:
  - number: 80
    name: http
    protocol: HTTP
  resolution: DNS
  location: MESH_EXTERNAL
```

#### Paso 2.2: Crear un Gateway de Salida (Egress)

Vinculamos un `Gateway` al pod `istio-egressgateway`.

Crea el archivo `egress-gateway-httpbin.yaml`:

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: Gateway
metadata:
  name: httpbin-egress-gateway
spec:
  selector:
    istio: egressgateway # Selecciona el pod del Egress Gateway
  servers:
  - port:
      number: 80
      name: http
      protocol: HTTP
    hosts:
    - httpbin.org # Solo para este host
```

#### Paso 2.3: Crear el VirtualService para enrutar al Egress

Interceptamos las llamadas a `httpbin.org` y las redirigimos al Egress Gateway.

Crea el archivo `vs-route-to-egress.yaml`:

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: route-to-egress
spec:
  hosts:
  - httpbin.org
  gateways:
  - mesh # Se aplica a llamadas originadas en la malla
  - httpbin-egress-gateway
  http:
  - match:
    - gateways:
      - mesh # Cuando la llamada viene de la malla...
    route:
    - destination:
        host: istio-egressgateway.istio-system.svc.cluster.local # ...enrútala al servicio del Egress
        port:
          number: 80
      weight: 100
  - match:
    - gateways:
      - httpbin-egress-gateway # Cuando la llamada llega al Egress...
    route:
    - destination:
        host: httpbin.org # ...déjala salir a su destino original
      weight: 100
```

#### Paso 2.4: Aplicar los Recursos

```bash
kubectl apply -f se-httpbin.yaml
kubectl apply -f egress-gateway-httpbin.yaml
kubectl apply -f vs-route-to-egress.yaml
```

-----

### 3. Verificación

#### Paso 3.1: Probar la Conectividad

La llamada `curl` debe seguir funcionando.

```bash
kubectl exec deploy/sleep -- curl -sL -o /dev/null -w "%{http_code}\n" http://httpbin.org/headers
# Debería seguir devolviendo 200
```

#### Paso 3.2: Verificar los Logs del Egress Gateway

1.  Obtén el nombre del pod de Egress:
    ```bash
    export EGRESS_POD=$(kubectl get pods -n istio-system -l istio=egressgateway -o jsonpath='{.items[0].metadata.name}')
    ```
2.  Muestra los logs del sidecar de ese pod:
    ```bash
    kubectl logs -f $EGRESS_POD -n istio-system -c istio-proxy
    ```
3.  En otra terminal, ejecuta el `curl` de `sleep` varias veces.
4.  **Resultado:** Verás nuevas entradas en los logs que muestran las peticiones `GET /headers` destinadas a `httpbin.org`.

*(Limpieza: `kubectl delete serviceentry httpbin-org`, `kubectl delete gateway httpbin-egress-gateway`, `kubectl delete virtualservice route-to-egress`)*

</details>

-----

## Práctica 18: Consumir un API Externa (ServiceEntry)

**Nivel:** Avanzado

**Objetivo:** Registrar un servicio externo (API) dentro de la malla de Istio usando `ServiceEntry`. Esto permite a Istio "ver" las llamadas a este servicio, permitiendo que Kiali lo muestre y que se apliquen políticas de Istio (como retries o timeouts).

**Componentes de Istio:** `ServiceEntry`

-----

### 1. Requisitos Previos

  * Istio instalado y `sleep` pod corriendo.
  * (Limpia la Práctica 17 si la hiciste).

-----

**Solución:**
<details>
<summary><b>Solución</b></summary>

#### Paso 2.1: Crear el ServiceEntry

Vamos a registrar `httpbin.org` en la malla.

Crea el archivo `se-httpbin-simple.yaml`:

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: ServiceEntry
metadata:
  name: httpbin-externo
spec:
  hosts:
  - httpbin.org # El FQDN del servicio externo
  ports:
  - number: 80
    name: http
    protocol: HTTP
  resolution: DNS # Istio debe resolver este host vía DNS
  location: MESH_EXTERNAL # Indica que es un servicio fuera de la malla
```

#### Paso 2.2: Aplicar el ServiceEntry

```bash
kubectl apply -f se-httpbin-simple.yaml
```

-----

### 3. Verificación

#### Paso 3.1: Probar la Conectividad de Nuevo

La petición `curl` debe seguir funcionando.

```bash
kubectl exec deploy/sleep -- curl -sL -o /dev/null -w "%{http_code}\n" http://httpbin.org/ip
# Debería devolver 200
```

#### Paso 3.2: Verificación con Kiali (La prueba clave)

1.  Abre Kiali: `istioctl dashboard kiali`
2.  Ve al "Graph" del namespace `default` y activa "Traffic Animation".
3.  Ejecuta el `curl` varias veces para generar tráfico.
4.  **Resultado:** Observa el gráfico de Kiali. Ahora verás un nodo nuevo etiquetado como `httpbin.org` y una flecha de tráfico animada fluyendo desde `sleep` hacia él.

*(Limpieza: `kubectl delete serviceentry httpbin-externo`)*

</details>

-----

## Práctica 19: Validación de JWT

**Nivel:** Avanzado

**Objetivo:** Proteger un servicio (ej. `productpage`) para que solo acepte peticiones que contengan un JSON Web Token (JWT) válido.

**Componentes de Istio:** `RequestAuthentication`, `AuthorizationPolicy`

-----

### 1. Requisitos Previos

  * Istio instalado.
  * Aplicación `bookinfo` desplegada y accesible.
  * Obtener la URL de `bookinfo` (`http://$GATEWAY_URL/productpage`).

-----

**Solución:**
<details>
<summary><b>Solución</b></summary>

#### Paso 2.1: Crear la Política de Autenticación (RequestAuthentication)

Le decimos a Istio *cómo* validar un JWT si lo encuentra. Usaremos un set de llaves (JWKS) de ejemplo de Istio.

Crea el archivo `jwt-request-auth.yaml`:

```yaml
apiVersion: "security.istio.io/v1beta1"
kind: "RequestAuthentication"
metadata:
  name: "jwt-productpage"
  namespace: default
spec:
  selector:
    matchLabels:
      app: productpage # Aplicar solo a productpage
  jwtRules:
  - issuer: "testing@secure.istio.io"
    jwksUri: "https://raw.githubusercontent.com/istio/istio/release-1.20/security/tools/jwt/samples/jwks.json"
```

#### Paso 2.2: Aplicar la Política de Autenticación

```bash
kubectl apply -f jwt-request-auth.yaml
```

*En este punto, la página sigue funcionando para todos. Istio sabe cómo validar el JWT, pero no lo exige.*

#### Paso 2.3: Crear la Política de Autorización (AuthorizationPolicy)

Ahora, *exigimos* la autenticación. Creamos una `AuthorizationPolicy` que aplica una regla `ALLOW` solo a las peticiones que tengan un principal JWT válido.

Crea el archivo `jwt-authz-policy.yaml`:

```yaml
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: "require-jwt-productpage"
  namespace: default
spec:
  selector:
    matchLabels:
      app: productpage
  action: ALLOW # Permitir
  rules:
  - from:
    - source:
        # ...solo si el principal (JWT) está presente y es válido
        requestPrincipals: ["testing@secure.istio.io/testing@secure.istio.io"]
```

#### Paso 2.4: Aplicar la Política de Autorización

```bash
kubectl apply -f jwt-authz-policy.yaml
```

-----

### 3. Verificación

#### Paso 3.1: Probar sin Token

1.  Abre tu URL `http://$GATEWAY_URL/productpage` en un navegador (asegúrate de estar "Signed out").
2.  **Resultado:** Verás un error **`RBAC: access denied`**.

#### Paso 3.2: Obtener un Token de Prueba (Simulado)

1.  Obtén un token de prueba (de los ejemplos de Istio):
    ```bash
    TOKEN=$(curl -s https://raw.githubusercontent.com/istio/istio/release-1.20/security/tools/jwt/samples/demo.jwt)
    ```
2.  Obtén tu `GATEWAY_URL` (de las prácticas anteriores).

#### Paso 3.3: Probar con un Token Válido

Realiza una petición `curl` al Ingress Gateway, añadiendo el encabezado `Authorization`.

```bash
curl -s "http://$GATEWAY_URL/productpage" --header "Authorization: Bearer $TOKEN" -o /dev/null -w "%{http_code}\n"
```

  * **Resultado:** Deberías obtener un **`200`**.

#### Paso 3.4: Probar con un Token Inválido

```bash
curl -s "http://$GATEWAY_URL/productpage" --header "Authorization: Bearer un-token-falso" -o /dev/null -w "%{http_code}\n"
```

  * **Resultado:** Deberías obtener un **`403`** (Forbidden).

*(Limpieza: `kubectl delete requestauthentication jwt-productpage`, `kubectl delete authorizationpolicy require-jwt-productpage`)*

</details>

-----

## Práctica 20: Inyección de Filtros WebAssembly (Wasm)

**Nivel:** Avanzado

**Objetivo:** Extender la funcionalidad del proxy Envoy de Istio inyectando un plugin WebAssembly (Wasm) personalizado para añadir una cabecera HTTP personalizada a las *respuestas* de un servicio.

**Componentes de Istio:** `WasmPlugin` (CRD)

-----

### 1. Requisitos Previos

  * Istio instalado (perfil `demo`).
  * Namespace `default` con inyección habilitada.
  * Los pods `httpbin` y `sleep` desplegados (de las Prácticas 2 y 5).

-----

**Solución:**
<details>
<summary><b>Solución</b></summary>

#### Paso 2.1: Crear el Recurso `WasmPlugin`

Le decimos a `istiod` que inyecte un plugin Wasm (desde una imagen OCI pública) en los sidecars de `httpbin` y que configure ese plugin para añadir una cabecera a las respuestas.

Crea el archivo `httpbin-wasm-plugin.yaml`:

```yaml
apiVersion: extensions.istio.io/v1alpha1
kind: WasmPlugin
metadata:
  name: header-injector-httpbin
  namespace: default # Debe estar en el mismo namespace que el pod
spec:
  # 1. A qué pods aplicar este plugin
  selector:
    matchLabels:
      app: httpbin # Aplicar solo a los pods de httpbin
      
  # 2. Dónde encontrar el plugin Wasm
  url: oci://ghcr.io/istio-ecosystem/wasm-extensions/header-append:1.0.0
  
  # 3. Fase del filtro
  phase: INBOUND_FILTER 

  # 4. Configuración específica para ESE plugin
  pluginConfig:
    headers:
      response: # Añadir a las cabeceras de respuesta (response)
        "X-Wasm-Injected": "hola-desde-wasm"
```

#### Paso 2.2: Aplicar el Recurso

```bash
kubectl apply -f httpbin-wasm-plugin.yaml
```

#### Paso 2.3: Esperar la Sincronización

`istiod` detectará esto y enviará la nueva configuración a los sidecars de `httpbin`. (Puede tardar unos segundos).

-----

### 3\. Verificación

#### Paso 3.1: Comprobar el Estado del Plugin

1.  Obtén el nombre del pod `httpbin`:
    ```bash
    export HTTPBIN_POD=$(kubectl get pods -l app=httpbin -o jsonpath='{.items[0].metadata.name}')
    ```
2.  Comprueba el estado del Wasm:
    ```bash
    istioctl proxy-config wasm $HTTPBIN_POD -o json
    ```
    Deberías ver una entrada para `header-injector-httpbin` con el estado `"VmStatus": "Ok"` o `"PluginStatus": "Ok"`.

#### Paso 3.2: Realizar una Petición (La prueba final)

Usaremos `sleep` para llamar a `httpbin`. Usaremos `curl -v` (verbose) para poder ver las **cabeceras de respuesta**.

```bash
kubectl exec deploy/sleep -- curl -v http://httpbin.default:8000/ip
```

#### Paso 3.3: Inspeccionar la Salida

Busca en la salida de `curl` las líneas que empiezan con `<` (cabeceras de respuesta).

```
* Trying 10.104.13.125:8000...
* Connected to httpbin.default (10.104.13.125) port 8000 (#0)
> GET /ip HTTP/1.1
> Host: httpbin.default:8000
> User-Agent: curl/7.88.1
> Accept: */*
> 
< HTTP/1.1 200 OK
< server: gunicorn
< ... (otras cabeceras)
< x-envoy-upstream-service-time: 10
< X-Wasm-Injected: hola-desde-wasm  <---------- ¡VERIFICADO!
< 
{
  "origin": "127.0.0.1, 10.244.0.1"
}
```

La presencia de la cabecera `X-Wasm-Injected` confirma que el plugin Wasm está activo y modificando el tráfico.

*(Limpieza: `kubectl delete wasmplugin header-injector-httpbin -n default`)*

</details>