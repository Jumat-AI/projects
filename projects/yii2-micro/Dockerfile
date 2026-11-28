# ==============================================================================
# Yii2 Micro — https://github.com/hoaaah/yii2-micro
# Multi-stage: clone (dikunci ke COMMIT_SHA) -> composer install -> Apache + PHP
# ==============================================================================

# ------------------------------------------------------------------------------
# STAGE 1: Cloner — ambil kode tepat di commit yang dikunci
# ------------------------------------------------------------------------------
FROM alpine/git:latest AS cloner
ARG REPO_URL="https://github.com/hoaaah/yii2-micro.git"
ARG COMMIT_SHA="3e8408cb403c7835eb2572faa0d5a018c580ac6e"
WORKDIR /source

RUN git init -q . && \
    git remote add origin "${REPO_URL}" && \
    git fetch -q --depth 1 origin "${COMMIT_SHA}" && \
    git checkout -q FETCH_HEAD && \
    test "$(git rev-parse HEAD)" = "${COMMIT_SHA}" && \
    rm -rf .git

# ------------------------------------------------------------------------------
# STAGE 2: Vendor — folder vendor/ tidak ikut di repo, install dari composer.lock
# ------------------------------------------------------------------------------
FROM composer:2 AS vendor
WORKDIR /app
COPY --from=cloner /source /app
# Composer >= 2.2 memblokir plugin yang tidak diizinkan eksplisit. yiisoft/yii2-composer
# adalah plugin resmi Yii2 (mendaftarkan extension); izin ditambahkan di sini karena
# composer.json repo belum memuat 'allow-plugins'.
RUN composer config --no-plugins allow-plugins.yiisoft/yii2-composer true && \
    composer install --no-dev --prefer-dist --no-interaction --no-progress --optimize-autoloader

# ------------------------------------------------------------------------------
# STAGE 3: Runtime — Apache + PHP 8.3 (pdo_sqlite & mbstring sudah bawaan image)
# ------------------------------------------------------------------------------
FROM php:8.3-apache AS runner

ENV APACHE_DOCUMENT_ROOT=/var/www/app/web

# - DocumentRoot ke folder web/ milik Yii (config.php, models, database tidak ikut terekspos)
# - Apache mendengarkan port 8080 agar bisa berjalan sebagai non-root
# - Paksa mode produksi: web/index.php di repo memakai YII_DEBUG=true, tapi hanya
#   lewat `defined(...) or define(...)`, jadi konstanta bisa didefinisikan lebih dulu
#   lewat auto_prepend_file tanpa mengubah kode aplikasi.
RUN sed -ri 's!/var/www/html!${APACHE_DOCUMENT_ROOT}!g' /etc/apache2/sites-available/*.conf /etc/apache2/apache2.conf && \
    sed -ri 's!Listen 80$!Listen 8080!' /etc/apache2/ports.conf && \
    sed -ri 's!<VirtualHost \*:80>!<VirtualHost *:8080>!' /etc/apache2/sites-available/000-default.conf && \
    cp "$PHP_INI_DIR/php.ini-production" "$PHP_INI_DIR/php.ini" && \
    printf '%s\n' '<?php' "define('YII_DEBUG', false);" "define('YII_ENV', 'prod');" > /usr/local/etc/php/yii-prod.php && \
    echo 'auto_prepend_file=/usr/local/etc/php/yii-prod.php' > "$PHP_INI_DIR/conf.d/zz-yii-prod.ini"

COPY --from=vendor --chown=www-data:www-data /app /var/www/app

# Database persisten: config.php repo memakai path tetap '@micro/database.sqlite'
# (satu folder dengan kode). Agar named volume tidak menimpa kode aplikasi, file DB
# dipindah ke /var/www/data (titik mount volume) dan lokasi lama diganti symlink.
# Saat volume baru pertama kali dibuat, Docker menyalin isi /var/www/data dari image
# (DB awal berisi tabel hasil migrasi) beserta kepemilikannya. Setelah itu data di
# volume dipakai terus dan tidak tertimpa saat image di-rebuild.
# SQLite butuh izin tulis pada file DB DAN foldernya (untuk file journal); SQLite
# >= 3.31 menaruh journal di samping file asli (target symlink), yaitu di volume.
RUN mkdir -p /var/www/data && \
    mv /var/www/app/database.sqlite /var/www/data/database.sqlite && \
    ln -s /var/www/data/database.sqlite /var/www/app/database.sqlite && \
    chown -R www-data:www-data /var/www/data

VOLUME /var/www/data

USER www-data

EXPOSE 8080
