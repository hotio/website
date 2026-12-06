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
<tr><td><div id="tag24762" onclick="CopyToClipboard('tag24762');return false;" class="tag-decoration">nightly</div><div id="tag12467" onclick="CopyToClipboard('tag12467');return false;" class="tag-decoration">nightly-ad4361c</div><div id="tag16615" onclick="CopyToClipboard('tag16615');return false;" class="tag-decoration">nightly-0e47cb0f454cead444499930c5c54ec559a221c0</div></td><td>Unstable</td><td><a href="https://github.com/hotio/stash/commit/ad4361cbbc63ecd0a51e6732e80ee5ba847ba34e" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/stash/actions/runs/47548635440" target="_blank">2026-12-05 17:34:30</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag18339" onclick="CopyToClipboard('tag18339');return false;" class="tag-decoration">release</div><div id="tag14385" onclick="CopyToClipboard('tag14385');return false;" class="tag-decoration">release-6b4feaa</div><div id="tag692" onclick="CopyToClipboard('tag692');return false;" class="tag-decoration">release-0.32.0</div><div id="tag23846" onclick="CopyToClipboard('tag23846');return false;" class="tag-decoration">release-v0</div><div id="tag19596" onclick="CopyToClipboard('tag19596');return false;" class="tag-decoration">release-v0.32</div><div id="tag12238" onclick="CopyToClipboard('tag12238');return false;" class="tag-decoration">release-v0.32.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/stash/commit/6b4feaa219c4f09f112fe3538a84cbda2aa42571" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/stash/actions/runs/47708173683" target="_blank">2026-12-06 22:07:55</a></td></tr>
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
