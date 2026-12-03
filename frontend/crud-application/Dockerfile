


# ==========================================
# ETAPA 1: CONSTRUCCION DE ANGULAR
# ==========================================
FROM node:20-alpine AS build

WORKDIR /app

# Copiar archivos de dependencias
COPY package*.json ./

# Instalar dependencias con reintentos
RUN npm ci --fetch-retries=5 --fetch-retry-mintimeout=20000 --fetch-retry-maxtimeout=120000

# Copiar el codigo fuente
COPY . .

# Construir aplicacion Angular
RUN npm run build

# ==========================================
# ETAPA 2: SERVIDOR NGINX
# ==========================================
FROM nginx:alpine

# Copiar archivos compilados de Angular
COPY --from=build /app/dist/angular-mean-crud-tutorial /usr/share/nginx/html

# Configurar NGINX como proxy inverso
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Exponer puerto 80
EXPOSE 80

# Iniciar NGINX
CMD ["nginx", "-g", "daemon off;"]
