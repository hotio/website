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
<tr><td><div id="tag29489" onclick="CopyToClipboard('tag29489');return false;" class="tag-decoration">nightly</div><div id="tag983" onclick="CopyToClipboard('tag983');return false;" class="tag-decoration">nightly-8573bdd</div><div id="tag4594" onclick="CopyToClipboard('tag4594');return false;" class="tag-decoration">nightly-1f8b89651abfbba38cd8ac304a551640887a1286</div></td><td>Unstable</td><td><a href="https://github.com/hotio/stash/commit/8573bdd9d6a1bf0ae693c200458f1bd23f3c63f7" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/stash/actions/runs/49533309942" target="_blank">2026-12-15 11:50:18</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag28140" onclick="CopyToClipboard('tag28140');return false;" class="tag-decoration">release</div><div id="tag15221" onclick="CopyToClipboard('tag15221');return false;" class="tag-decoration">release-710b620</div><div id="tag32513" onclick="CopyToClipboard('tag32513');return false;" class="tag-decoration">release-0.32.1</div><div id="tag7022" onclick="CopyToClipboard('tag7022');return false;" class="tag-decoration">release-v0</div><div id="tag7694" onclick="CopyToClipboard('tag7694');return false;" class="tag-decoration">release-v0.32</div><div id="tag15608" onclick="CopyToClipboard('tag15608');return false;" class="tag-decoration">release-v0.32.1</div></td><td>Releases</td><td><a href="https://github.com/hotio/stash/commit/710b620e474959290fca883dcb04e4e20da106e9" target="_blank">Modified: meta.json, packages.txt</a></td><td><a href="https://github.com/hotio/stash/actions/runs/49845660149" target="_blank">2026-12-16 16:24:54</a></td></tr>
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
