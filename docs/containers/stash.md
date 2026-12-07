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
<tr><td><div id="tag32009" onclick="CopyToClipboard('tag32009');return false;" class="tag-decoration">nightly</div><div id="tag1294" onclick="CopyToClipboard('tag1294');return false;" class="tag-decoration">nightly-63f82e6</div><div id="tag266" onclick="CopyToClipboard('tag266');return false;" class="tag-decoration">nightly-8777c0beed0605b4620341fb9de9a6467132f1b3</div></td><td>Unstable</td><td><a href="https://github.com/hotio/stash/commit/63f82e686324f6912af6392b44600b5a78a503ed" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/stash/actions/runs/47745279825" target="_blank">2026-12-07 03:51:56</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag13894" onclick="CopyToClipboard('tag13894');return false;" class="tag-decoration">release</div><div id="tag9541" onclick="CopyToClipboard('tag9541');return false;" class="tag-decoration">release-6b4feaa</div><div id="tag26282" onclick="CopyToClipboard('tag26282');return false;" class="tag-decoration">release-0.32.0</div><div id="tag21224" onclick="CopyToClipboard('tag21224');return false;" class="tag-decoration">release-v0</div><div id="tag15008" onclick="CopyToClipboard('tag15008');return false;" class="tag-decoration">release-v0.32</div><div id="tag6199" onclick="CopyToClipboard('tag6199');return false;" class="tag-decoration">release-v0.32.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/stash/commit/6b4feaa219c4f09f112fe3538a84cbda2aa42571" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/stash/actions/runs/47708173683" target="_blank">2026-12-06 22:07:55</a></td></tr>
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
