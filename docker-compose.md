```
version: '3.1'
services:
  postgresql:
    image: postgres:9.5
    ports:
      - "5432:5432"
    environment:
      POSTGRES_USER: root
      POSTGRES_PASSWORD: root
  adminer:
    image: adminer
    depends_on:
      - postgresql
    ports:
      - 8080:8080
```