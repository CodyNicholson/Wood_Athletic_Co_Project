# Static site: no build step. Only the files the page loads are copied into the image (the design kit
# in assets/ holds far more than this page uses).
# Unprivileged nginx runs as uid 101, not root. It can still listen on 80 because Docker lets
# containers bind low ports (net.ipv4.ip_unprivileged_port_start=0).
FROM nginxinc/nginx-unprivileged:1.31-alpine

COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY security-headers.conf /etc/nginx/snippets/security-headers.conf

WORKDIR /usr/share/nginx/html
COPY index.html favicon.svg share.jpg ./
COPY assets/system.css assets/system.js assets/
COPY assets/img/ assets/img/
COPY assets/motion/motion.css assets/motion/motion.js assets/motion/
COPY assets/backgrounds/backgrounds.css assets/backgrounds/backgrounds.js assets/backgrounds/
COPY assets/layout/layout.css assets/layout/layout.js assets/layout/
COPY assets/icons/icon.css assets/icons/
COPY assets/ui/cards.css assets/ui/ui.js assets/ui/
COPY assets/moments/moments.js assets/moments/lib.js assets/moments/
COPY assets/moments/pinned-chapters/moment.css assets/moments/pinned-chapters/moment.js assets/moments/pinned-chapters/
COPY assets/moments/picture-develops/moment.css assets/moments/picture-develops/moment.js assets/moments/picture-develops/

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
