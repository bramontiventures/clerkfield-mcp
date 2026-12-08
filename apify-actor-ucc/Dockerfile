FROM apify/actor-node:22

COPY package*.json ./
RUN npm --quiet set progress=false \
    && npm install --omit=dev --omit=optional \
    && echo "Installed NPM packages:" \
    && (npm list --omit=dev --all || true)

COPY . ./

# This Actor only searches UCC liens (src/main.js reads it; without a key it lists coverage).
ENV CLERKFIELD_OPERATION=searchLiens

CMD npm start --silent
