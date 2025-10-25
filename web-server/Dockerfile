# web-server/Dockerfile

# ใช้ Alpine Linux ที่มี Nginx เป็น Base Image
FROM nginx:stable-alpine

# ลบไฟล์ default html ของ Nginx
RUN rm -rf /usr/share/nginx/html/*

# คัดลอกโค้ดเว็บจาก local directory ไปยัง Nginx webroot
# ในการใช้งานจริง โค้ดเว็บของ นศ. จะถูกวางไว้ใน web-server/
COPY . /usr/share/nginx/html/

# เปิดเผยพอร์ต 80
EXPOSE 80

# สั่งให้ Nginx ทำงาน (เป็น default command ของ base image อยู่แล้ว)
# CMD ["nginx", "-g", "daemon off;"]
