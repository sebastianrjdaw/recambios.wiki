### **Lista de Tareas Principales para el Desarrollo de la Web (Usando Docker en Local)**

---

#### **Fase 1: Configuración del Entorno Local**
1. **Preparar el entorno Docker:**
   - [ ] Configurar el archivo `docker-compose.yml` para WordPress, MySQL y phpMyAdmin.
   - [ ] Crear los volúmenes locales para persistencia (`wordpress/` y `db_data/`).
   - [ ] Levantar los contenedores con `docker-compose up -d`.
   - [ ] Acceder a WordPress en `http://localhost:8000`.

2. **Instalar WordPress en el entorno local:**
   - [ ] Completar el asistente de instalación de WordPress.
   - [ ] Crear el usuario administrador.

---

#### **Fase 2: Instalación y Configuración de WooCommerce**
1. **Instalar WooCommerce:**
   - [ ] Descargar e instalar el plugin WooCommerce desde el repositorio oficial.
   - [ ] Configurar el asistente inicial (moneda, impuestos, zonas de envío, páginas básicas).

2. **Configurar métodos de pago:**
   - [ ] Instalar y configurar **WooCommerce Redsys Gateway** para pagos con tarjeta.
   - [ ] Habilitar la opción de transferencia bancaria.
   - [ ] Configurar el método de pago contra reembolso.

3. **Configurar opciones de envío:**
   - [ ] Configurar las zonas de envío y tarifas básicas en WooCommerce.
   - [ ] Instalar el plugin **Flexible Shipping** para reglas avanzadas.
   - [ ] Configurar integración con GLS (opcional).

---

#### **Fase 3: Personalización de la Web**
1. **Instalación y configuración del tema:**
   - [ ] Instalar y activar un tema compatible con WooCommerce (Astra, Storefront, etc.).
   - [ ] Personalizar el diseño básico desde el personalizador de WordPress.

2. **Diseñar las páginas clave:**
   - [ ] Página de inicio: Mostrar productos destacados, categorías y promociones.
   - [ ] Página de contacto: Incluir formulario y datos del autónomo.
   - [ ] Página de términos y condiciones, políticas de privacidad y cookies.

3. **Configurar el carrito y el checkout:**
   - [ ] Personalizar los campos del checkout según las necesidades del cliente.
   - [ ] Verificar que las páginas de carrito y checkout están configuradas correctamente.

---

#### **Fase 4: Gestión de Productos**
1. **Configurar categorías y atributos:**
   - [ ] Crear categorías principales (ej.: por marca, tipo de pieza, modelo de coche).
   - [ ] Configurar atributos de producto (compatibilidad, color, material).

2. **Añadir productos iniciales:**
   - [ ] Subir imágenes y descripciones de productos.
   - [ ] Configurar precios, inventario y opciones de envío.
   - [ ] Verificar que los productos se muestran correctamente en la tienda.

---

#### **Fase 5: Configuración de Usuarios y Correos**
1. **Configurar el registro de usuarios:**
   - [ ] Activar el registro en la página de Mi Cuenta.
   - [ ] Configurar la página para que los usuarios puedan ver pedidos y actualizar datos.

2. **Configurar notificaciones por correo:**
   - [ ] Instalar y configurar **WP Mail SMTP** para correos electrónicos.
   - [ ] Personalizar plantillas de correo con **Kadence WooCommerce Email Designer**.

---

#### **Fase 6: Pruebas y Ajustes en Local**
1. **Pruebas de funcionalidad:**
   - [ ] Verificar el proceso de compra completo (carrito, checkout y correos).
   - [ ] Probar los métodos de pago (modo sandbox para Redsys).
   - [ ] Probar las reglas de envío configuradas.

2. **Optimización del sitio:**
   - [ ] Instalar y configurar **LiteSpeed Cache** para mejorar el rendimiento.
   - [ ] Optimizar imágenes con un plugin gratuito como **Smush**.

3. **SEO y análisis:**
   - [ ] Configurar **Rank Math SEO** para optimizar productos y páginas.
   - [ ] Instalar **MonsterInsights** para integrar Google Analytics.

---

#### **Fase 7: Migración a Producción en Hostinger**
1. **Preparar el sitio para la migración:**
   - [ ] Instalar el plugin **All-in-One WP Migration** en el entorno local.
   - [ ] Exportar el sitio completo como un archivo `.wpress`.

2. **Configurar el hosting en Hostinger:**
   - [ ] Instalar WordPress en Hostinger.
   - [ ] Configurar el dominio y SSL.

3. **Subir el sitio a Hostinger:**
   - [ ] Instalar el plugin **All-in-One WP Migration** en Hostinger.
   - [ ] Importar el archivo `.wpress` exportado desde el entorno local.

4. **Verificar funcionalidad en producción:**
   - [ ] Revisar enlaces, procesos de compra y correos en el entorno de producción.
   - [ ] Probar métodos de pago y envíos en producción.

---

#### **Fase 8: Post-Lanzamiento**
1. **Revisión y seguimiento:**
   - [ ] Monitorizar el rendimiento y la seguridad con **Wordfence Security**.
   - [ ] Configurar copias de seguridad automáticas con **UpdraftPlus**.

2. **Optimización continua:**
   - [ ] Revisar el SEO y ajustar palabras clave según el tráfico.
   - [ ] Añadir nuevos productos y promociones.

---

### **Duración Aproximada:**
- **Fase 1 a 6 (Desarrollo Local):** 7-10 días.
- **Fase 7 (Migración a Producción):** 1-2 días.
- **Fase 8 (Post-Lanzamiento):** Continuo.
