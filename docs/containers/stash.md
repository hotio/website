---
hide:
  - toc
title: hotio/stash
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/stash){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/stash){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/stashapp/stash){ class="header-links" target="_blank" rel="noopener" }  

<div id="tags-table">
  <table>
    <thead>
      <tr>
        <th>Tags <span class="twemoji" title="Click Tag to Copy"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M11 9h2V7h-2m1 13c-4.41 0-8-3.59-8-8s3.59-8 8-8 8 3.59 8 8-3.59 8-8 8m0-18A10 10 0 0 0 2 12a10 10 0 0 0 10 10 10 10 0 0 0 10-10A10 10 0 0 0 12 2m-1 15h2v-6h-2z"></path></svg></span></th>
        <th>Description</th>
        <th>Commit</th>
        <th>Last Updated</th>
      </tr>
    </thead>
    <tbody id="tags-table-body">
<tr><td><div id="tag16887" onclick="CopyToClipboard('tag16887');return false;" class="tag-decoration">nightly</div><div id="tag32077" onclick="CopyToClipboard('tag32077');return false;" class="tag-decoration">nightly-7248cf2</div><div id="tag20916" onclick="CopyToClipboard('tag20916');return false;" class="tag-decoration">nightly-86b6bc55d6a1a3a054fcd665c040c319887c82cc</div></td><td>Unstable</td><td><a href="https://github.com/hotio/stash/commit/7248cf2f52ff6adf51656c67b3ef329342e80036" target="_blank">Modified: meta.json, packages.txt</a></td><td><a href="https://github.com/hotio/stash/actions/runs/47121666275" target="_blank">2026-12-03 13:59:46</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag21077" onclick="CopyToClipboard('tag21077');return false;" class="tag-decoration">release</div><div id="tag18935" onclick="CopyToClipboard('tag18935');return false;" class="tag-decoration">release-bb9db08</div><div id="tag16882" onclick="CopyToClipboard('tag16882');return false;" class="tag-decoration">release-0.32.0</div><div id="tag22261" onclick="CopyToClipboard('tag22261');return false;" class="tag-decoration">release-v0</div><div id="tag8208" onclick="CopyToClipboard('tag8208');return false;" class="tag-decoration">release-v0.32</div><div id="tag9653" onclick="CopyToClipboard('tag9653');return false;" class="tag-decoration">release-v0.32.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/stash/commit/bb9db0857dfe7cc52d036a17874b6a79ccee61c7" target="_blank">Modified: meta.json, packages.txt</a></td><td><a href="https://github.com/hotio/stash/actions/runs/47121650248" target="_blank">2026-12-03 13:59:41</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="stash" \
        -p 9999:9999 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="9999/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/stash
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      stash:
        container_name: stash
        image: ghcr.io/hotio/stash
        ports:
          - "9999:9999"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=9999/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
