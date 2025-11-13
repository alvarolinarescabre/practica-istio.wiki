# ¡Bienvenidos a la Prácticas de Istio!

¡Excelente\! Una más para la colección.

Esta práctica es una de las más avanzadas y muestra el verdadero poder de extensibilidad de Istio: modificar el comportamiento del proxy (Envoy) directamente usando **WebAssembly (Wasm)**.

-----

-----

# Práctica 20: Inyección de Filtros WebAssembly (Wasm)

**Nivel:** Avanzado (¡El de verdad\!)

**Objetivo:** Extender la funcionalidad del proxy Envoy de Istio inyectando un plugin WebAssembly (Wasm) personalizado. En esta práctica, usaremos un plugin de ejemplo para añadir una cabecera HTTP personalizada a las *respuestas* de un servicio, sin modificar el código de la aplicación.

**Componentes de Istio:** `WasmPlugin` (CRD)

-----

## 1\. Requisitos Previos

  * Istio instalado (perfil `demo`).
  * Namespace `default` con inyección habilitada.
  * Los pods `httpbin` y `sleep` desplegados (de las Prácticas 2 y 5).
    ```bash
    # Si no los tienes, desde la carpeta de Istio:
    kubectl apply -f samples/httpbin/httpbin.yaml
    kubectl apply -f samples/sleep/sleep.yaml

    # Verifica que estén 2/2
    kubectl get pods -l app=httpbin
    kubectl get pods -l app=sleep
    ```

-----

## 2\. Pasos (Solución)

### Paso 2.1: Entender el Escenario

Queremos que *cada respuesta* del servicio `httpbin` incluya una nueva cabecera, por ejemplo: `X-Wasm-Injected: hello-world`. La aplicación `httpbin` no hace esto. En lugar de modificar su código, le diremos al *sidecar* de `httpbin` que intercepte todas las respuestas y añada esta cabecera antes de devolverla al cliente (el pod `sleep`).

### Paso 2.2: Crear el Recurso `WasmPlugin`

Istio proporciona un CRD (Custom Resource Definition) llamado `WasmPlugin` para gestionar esto. Le dice a `istiod` que busque un módulo Wasm (compilado) en una URL (generalmente una imagen OCI en un registro como GHCR) y lo inyecte en los proxies de los pods que coincidan con un `selector`.

Crea el archivo `httpbin-wasm-plugin.yaml`:

```yaml
apiVersion: extensions.istio.io/v1alpha1
kind: WasmPlugin
metadata:
  name: header-injector-httpbin
  namespace: default # Importante: debe estar en el mismo namespace que el pod
spec:
  # 1. A qué pods aplicar este plugin
  selector:
    matchLabels:
      app: httpbin # Aplicar solo a los pods de httpbin
      
  # 2. Dónde encontrar el plugin Wasm
  # (Esta es una imagen OCI pública con un plugin de ejemplo)
  url: oci://ghcr.io/istio-ecosystem/wasm-extensions/header-append:1.0.0
  
  # 3. Fase del filtro (cuándo debe ejecutarse)
  phase: INBOUND_FILTER # Se ejecuta en el tráfico entrante al pod

  # 4. Configuración específica para ESE plugin
  # (Este plugin en particular lee esta config
  # para saber qué cabeceras añadir)
  pluginConfig:
    headers:
      response: # Añadir a las cabeceras de respuesta (response)
        "X-Wasm-Injected": "hola-desde-wasm"
```

### Paso 2.3: Aplicar el Recurso

```bash
kubectl apply -f httpbin-wasm-plugin.yaml
```

### Paso 2.4: Esperar la Sincronización

`istiod` detectará este recurso y comenzará a enviar la nueva configuración a los sidecars de `httpbin`. Esto puede tardar unos segundos. Istio tiene que descargar la imagen OCI y cargar el módulo Wasm en el proxy Envoy.

-----

## 3\. Verificación

### Paso 3.1: Comprobar el Estado del Plugin

Puedes preguntarle a `istioctl` si el plugin se ha cargado correctamente en el pod.

1.  Obtén el nombre del pod `httpbin`:
    ```bash
    export HTTPBIN_POD=$(kubectl get pods -l app=httpbin -o jsonpath='{.items[0].metadata.name}')
    ```
2.  Comprueba el estado del Wasm:
    ```bash
    istioctl proxy-config wasm $HTTPBIN_POD -o json
    ```
    Deberías ver una entrada para `header-injector-httpbin` con el estado `"VmStatus": "Ok"` o `"PluginStatus": "Ok"`, indicando que se cargó.

### Paso 3.2: Realizar una Petición (La prueba final)

Ahora, usaremos `sleep` para llamar a `httpbin`. Usaremos `curl -v` (verbose) para poder ver las **cabeceras de respuesta**.

```bash
kubectl exec deploy/sleep -- curl -v http://httpbin.default:8000/ip
```

### Paso 3.3: Inspeccionar la Salida

Busca en la salida de `curl` las líneas que empiezan con `<`. Esas son las cabeceras de respuesta.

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
< date: Thu, 13 Nov 2025 18:10:00 GMT
< content-type: application/json
< content-length: 33
< access-control-allow-origin: *
< access-control-allow-credentials: true
< x-envoy-upstream-service-time: 10
< X-Wasm-Injected: hola-desde-wasm  <---------- ¡¡¡AQUÍ ESTÁ!!!
< 
{
  "origin": "127.0.0.1, 10.244.0.1"
}
```

Si ves la cabecera **`X-Wasm-Injected: hola-desde-wasm`**, ¡felicidades\! Has modificado con éxito el comportamiento del proxy Envoy en tiempo de ejecución usando WebAssembly, extendiendo la malla de servicios a tu voluntad.