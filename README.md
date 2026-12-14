# Gemini Omni Flash reference-image proof assets

Proof assets for openclaw/openclaw#222131 (Google video generation through Gemini Omni Flash).

- `omni-reference-robot.png`: synthetic 640x360 reference image passed to `video_generate` with `imageRoles: ["reference_image"]`.
- `omni-reference-image-360p.mp4`: the clip that an isolated OpenClaw Gateway delivered into the session. Model `google/gemini-omni-1.2-flash`, 3 s, 360P, 16:9, `audio: false` (reported as an ignored override). The bytes are unmodified from Google's output and keep Google's C2PA content credential.
- `omni-reference-compare.png`: frame at 1.5 s (left) next to the reference image (right).

These files are hosted on this orphan branch only so the pull request can embed them. They are not part of any code change.
