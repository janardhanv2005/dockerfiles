FROM almalinux:9
RUN dnf install nginx -y
RUN "rm -rf /user/share/nginx/html/"
COPY qi/ /user/share/nginx/html/
CMD ["nginx", "-g", "daemon off;"]