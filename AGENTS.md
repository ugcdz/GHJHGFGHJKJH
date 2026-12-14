<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting
> published git history — force pushing, or rebasing/amending/squashing commits
> that are already pushed — as it rewrites history on Lovable's side and the
> user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in
> the editor, so keep the branch in a working state.
<!-- LOVABLE:END -->

<!-- Project rules -->
- App installers live in a private storage bucket and reach visitors through signed download links, because public buckets are blocked by workspace policy.
- The apps catalog is edited only from `/admin`, unlocked by the server-side `ADMIN_CODE` secret into an encrypted session cookie; all admin writes go through server functions that check that session, never client-side state, and the code never ships in the browser bundle.
