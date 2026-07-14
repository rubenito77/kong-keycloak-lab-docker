# API Gateway Kong + Keycloak JWT Authentication Lab

Este repositorio contiene un entorno de laboratorio completo para aprender a proteger microservicios utilizando **Kong API Gateway (OSS)** y **Keycloak** como Proveedor de Identidad (IdP) mediante tokens **JWT (RS256)** de firma asimétrica.

La arquitectura simula un entorno productivo real corriendo sobre **Podman / Docker Compose** de forma totalmente declarativa (DB-less para Kong).

## 🚀 Arquitectura del Flujo

1. El Cliente solicita un token a **Keycloak** enviando sus credenciales.
2. Keycloak firma un **JWT (RS256)** con su clave privada y lo devuelve al cliente.
3. El Cliente realiza una petición a la ruta `/catalogo` expuesta por **Kong** enviando el JWT en la cabecera `Authorization`.
4. Kong valida la firma del token utilizando la clave pública de Keycloak.
5. Si el token es válido, Kong inyecta las cabeceras de usuario correspondientes y redirige la petición de forma segura al **Servicio de Catálogo** (Mock).

## 🛠️ Requisitos Previos

- Podman (o Docker)
- podman-compose (o docker-compose)
- `jq` (para procesar el JSON del token en consola)

## 📦 Despliegue del Laboratorio

1. Clona este repositorio:
   ```bash
   git clone [https://github.com/TU-USUARIO/kong-keycloak-lab.git](https://github.com/TU-USUARIO/kong-keycloak-lab.git)
   cd kong-keycloak-lab

2. Levanta los contenedores:

podman-compose up -d

3.Verifica que todos los servicios estén corriendo (kong-gateway, keycloak, servicio-catalogo, postgres-keycloak):

podman ps

⚙️ Configuración del Laboratorio
1. Obtener la Clave Pública de Keycloak
Accede a la consola de administración en http://localhost:8080 (admin/admin).

Ve a Realm Settings -> Keys -> pestaña RS256 (SIG) y copia la clave pública activa.

Pega dicha clave dentro del archivo kong/kong.yml en la propiedad rsa_public_key.

4. Reiniciar Kong
podman restart kong-gateway

🧪 Pruebas de Funcionamiento
Paso 1: Intentar acceder sin token (Falla)
curl -i http://localhost:8000/catalogo

# Retorna 401 Unauthorized
Paso 2: Obtener un token e invocar el servicio (Éxito)

# Solicita el token y lo almacena automáticamente en una variable usando jq
TOKEN=$(curl -s -X POST "http://localhost:8080/realms/master/protocol/openid-connect/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=carlos" \
  -d "password=carlos123" \
  -d "grant_type=password" \
  -d "client_id=admin-cli" | jq -r '.access_token')

# Realiza la petición a través de Kong
curl -i -H "Authorization: Bearer $TOKEN" http://localhost:8000/catalogo
# Retorna 200 OK con los datos del usuario inyectados por Kong
