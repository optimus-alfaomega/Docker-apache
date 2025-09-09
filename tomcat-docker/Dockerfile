# Usar la imagen oficial de Tomcat como base
FROM tomcat:alpine

# Copiar el contenido personalizado al directorio webapps/ROOT de Tomcat
COPY webapps/ROOT/ /usr/local/tomcat/webapps/ROOT/

# Exponer el puerto 8080 (puerto por defecto de Tomcat)
EXPOSE 8080