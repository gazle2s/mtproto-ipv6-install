#!/bin/bash
set -e

# Цвета для вывода
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
NC='\033[0m' # No Color

echo -e "${GREEN}"
echo "========================================="
echo "   Установка MTProto Proxy (только IPv6)"
echo "=========================================${NC}"
echo ""

# 1. Проверка и установка Docker
if ! command -v docker &>/dev/null; then
    echo -e "${YELLOW}📦 Устанавливаю Docker...${NC}"
    apt-get update -qq
    apt-get install -y -qq docker.io >/dev/null 2>&1
    systemctl enable --now docker >/dev/null 2>&1
    echo -e "   ${GREEN}✅ Docker установлен${NC}"
else
    echo -e "   ${GREEN}✅ Docker уже установлен${NC}"
fi

# 2. Генерация fake-TLS секрета
RAND_PART=$(head -c 16 /dev/urandom | xxd -ps -c 256)
SECRET="ee${RAND_PART}7777772e676f6f676c652e636f6d"
echo -e "   ${GREEN}✅ Сгенерирован fake-TLS секрет${NC}"

# 3. Определение глобального IPv6 адреса сервера
echo -e "${YELLOW}🌐 Определяю IPv6 адрес сервера...${NC}"
# Получаем список глобальных IPv6 адресов (исключаем локальные и служебные)
IPV6_LIST=$(ip -6 addr show scope global | grep inet6 | awk '{print $2}' | cut -d'/' -f1 | head -n 1)

if [ -z "$IPV6_LIST" ]; then
    echo -e "${RED}❌ Не удалось найти глобальный IPv6 адрес!${NC}"
    echo "Убедитесь, что на сервере настроен IPv6 и повторите попытку."
    exit 1
fi

# Берём первый адрес
IPV6=$IPV6_LIST
echo -e "   ${GREEN}✅ Найден IPv6: ${IPV6}${NC}"

# 4. Создание конфигурации для прокси
echo -e "${YELLOW}📝 Создаю конфигурационный файл...${NC}"
mkdir -p /opt/mtg

cat > /opt/mtg/config.toml <<EOF
# MTProto Proxy конфиг для IPv6
secret = "${SECRET}"
bind-to = "[::]:3128"          # Слушаем все IPv6 интерфейсы
prefer-ip = "prefer-ipv6"      # Предпочитаем IPv6 для подключения к Telegram
allow-fallback-on-unknown-dc = true
concurrency = 8192
tolerate-time-skewness = "5s"

[network]
doh-ip = "1.1.1.1"

[network.timeout]
tcp = "10s"
http = "10s"
idle = "60s"
EOF

echo -e "   ${GREEN}✅ Конфиг создан (/opt/mtg/config.toml)${NC}"

# 5. Остановка и удаление старого контейнера (если есть)
docker rm -f mtg 2>/dev/null || true

# 6. Запуск нового контейнера
echo -e "${YELLOW}🚀 Запускаю прокси-контейнер...${NC}"
docker run -d \
    --name mtg \
    --restart always \
    -p 443:3128 \
    -v /opt/mtg/config.toml:/config.toml:ro \
    nineseconds/mtg:2 run /config.toml >/dev/null

sleep 3

# 7. Проверка запуска
if docker ps | grep -q mtg; then
    echo -e "   ${GREEN}✅ Прокси успешно запущен${NC}"
else
    echo -e "${RED}❌ Ошибка запуска! Логи:${NC}"
    docker logs mtg
    exit 1
fi

# 8. Формирование ссылки для Telegram
# Для IPv6 адрес нужно заключать в квадратные скобки
LINK="https://t.me/proxy?server=[${IPV6}]&port=443&secret=${SECRET}"

echo ""
echo -e "${GREEN}=========================================${NC}"
echo -e "${GREEN}✅ Установка завершена!${NC}"
echo ""
echo "📎 Ваша ссылка для подключения (IPv6):"
echo ""
echo -e "${YELLOW}   ${LINK}${NC}"
echo ""
echo "Отправьте эту ссылку в любой чат Telegram и нажмите «Подключить прокси»."
echo -e "${GREEN}=========================================${NC}"
