# Usar la imagen oficial de Apache HTTP Server como base
FROM httpd:alpine

# Copiar archivos estáticos al directorio raíz de Apache
COPY html/ /usr/local/apache2/htdocs/

# Exponer el puerto 80
EXPOSE 80