FROM node:22-slim

ENV TZ=Asia/Tokyo

WORKDIR /app

# 1. 依存関係ファイルのみを先にコピー（キャッシュ最適化）
COPY package.json package-lock.json ./

# 2. 依存関係の厳密なインストール
RUN npm ci

# 3. アプリケーションコードのコピー
COPY . .

EXPOSE 3000

CMD ["npm", "run", "dev"]