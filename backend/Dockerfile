FROM ruby:4.0.2-slim

ENV LANG=C.UTF-8
ENV TZ=Asia/Tokyo

RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    git \
    curl \
    libpq-dev \
    pkg-config \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

COPY Gemfile Gemfile.lock ./
RUN bundle config set path '/bundle' \
    && bundle install --jobs=4 --retry=3

COPY . .

CMD ["bash"]