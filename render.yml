name: Render Reel

on:
  workflow_dispatch:
    inputs:
      video_id:
        description: Unique video id (letters, digits, dashes)
        required: true
      narration:
        description: Narration text (about 110-140 words)
        required: true
      queries:
        description: Comma-separated stock footage searches (4-6)
        required: true

permissions:
  contents: write

concurrency: render

jobs:
  render:
    runs-on: ubuntu-latest
    timeout-minutes: 20
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install tools
        run: |
          sudo apt-get update
          sudo apt-get install -y fonts-dejavu-core
          pip install "edge-tts>=7,<8" requests

      - name: Render video
        env:
          VIDEO_ID: ${{ inputs.video_id }}
          NARRATION: ${{ inputs.narration }}
          QUERIES: ${{ inputs.queries }}
          PEXELS_API_KEY: ${{ secrets.PEXELS_API_KEY }}
        run: python render.py

      - name: Publish to GitHub Pages and notify Make
        env:
          VIDEO_ID: ${{ inputs.video_id }}
          GH_TOKEN: ${{ github.token }}
          MAKE_CALLBACK_URL: ${{ secrets.MAKE_CALLBACK_URL }}
        run: |
          set -e
          REPO_URL="https://x-access-token:${GH_TOKEN}@github.com/${GITHUB_REPOSITORY}.git"
          rm -rf old pages
          if git ls-remote --exit-code --heads "$REPO_URL" gh-pages >/dev/null 2>&1; then
            git clone --branch gh-pages --depth 1 "$REPO_URL" old
          fi
          mkdir -p pages/videos
          if [ -d old/videos ]; then cp old/videos/*.mp4 pages/videos/ 2>/dev/null || true; fi
          cp "out/${VIDEO_ID}.mp4" pages/videos/
          # keep only the newest 10 videos
          ls -1t pages/videos/*.mp4 | tail -n +11 | xargs -r rm -f
          touch pages/.nojekyll
          cd pages
          git init -b gh-pages
          git config user.name "reels-bot"
          git config user.email "reels-bot@users.noreply.github.com"
          git add -A
          git commit -m "video ${VIDEO_ID}"
          git push -f "$REPO_URL" gh-pages
          cd ..

          OWNER="${GITHUB_REPOSITORY_OWNER,,}"
          REPO="${GITHUB_REPOSITORY#*/}"
          URL="https://${OWNER}.github.io/${REPO}/videos/${VIDEO_ID}.mp4"
          code=000
          for i in $(seq 1 30); do
            code=$(curl -s -o /dev/null -w "%{http_code}" -I "$URL" || true)
            [ "$code" = "200" ] && break
            sleep 10
          done
          echo "Video URL: $URL (HTTP $code)"
          if [ -n "$MAKE_CALLBACK_URL" ]; then
            curl -s -X POST -H "Content-Type: application/json" \
              -d "{\"video_id\":\"${VIDEO_ID}\",\"video_url\":\"${URL}\",\"http_status\":\"${code}\"}" \
              "$MAKE_CALLBACK_URL"
          fi
