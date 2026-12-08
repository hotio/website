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
<tr><td><div id="tag17537" onclick="CopyToClipboard('tag17537');return false;" class="tag-decoration">nightly</div><div id="tag21446" onclick="CopyToClipboard('tag21446');return false;" class="tag-decoration">nightly-b7673f0</div><div id="tag29045" onclick="CopyToClipboard('tag29045');return false;" class="tag-decoration">nightly-8777c0beed0605b4620341fb9de9a6467132f1b3</div></td><td>Unstable</td><td><a href="https://github.com/hotio/stash/commit/b7673f00c77990b17a0cbee280f3ba5df75c21f4" target="_blank">Modified: packages.txt</a></td><td><a href="https://github.com/hotio/stash/actions/runs/47841039650" target="_blank">2026-12-07 14:22:03</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag8219" onclick="CopyToClipboard('tag8219');return false;" class="tag-decoration">release</div><div id="tag24756" onclick="CopyToClipboard('tag24756');return false;" class="tag-decoration">release-95c94dd</div><div id="tag22629" onclick="CopyToClipboard('tag22629');return false;" class="tag-decoration">release-0.32.0</div><div id="tag818" onclick="CopyToClipboard('tag818');return false;" class="tag-decoration">release-v0</div><div id="tag12292" onclick="CopyToClipboard('tag12292');return false;" class="tag-decoration">release-v0.32</div><div id="tag23230" onclick="CopyToClipboard('tag23230');return false;" class="tag-decoration">release-v0.32.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/stash/commit/95c94ddf342996f63de25f7ef9fc83c71bef07bb" target="_blank">Modified: meta.json, packages.txt</a></td><td><a href="https://github.com/hotio/stash/actions/runs/47982201975" target="_blank">2026-12-08 03:52:34</a></td></tr>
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
