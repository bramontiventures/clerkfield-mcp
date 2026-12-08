FROM apify/actor-node:22

COPY package*.json ./
RUN npm --quiet set progress=false \
    && npm install --omit=dev --omit=optional \
    && echo "Installed NPM packages:" \
    && (npm list --omit=dev --all || true)

COPY . ./

# This Actor only checks businesses against the state registry (src/main.js reads it; without a key it lists coverage).
ENV CLERKFIELD_OPERATION=verifyBusiness

CMD npm start --silent
