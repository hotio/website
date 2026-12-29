---
hide:
  - toc
title: hotio/jackett
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/jackett){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/jackett){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/jackett/jackett){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag20501" onclick="CopyToClipboard('tag20501');return false;" class="tag-decoration">release</div><div id="tag3922" onclick="CopyToClipboard('tag3922');return false;" class="tag-decoration">release-2468e47</div><div id="tag26956" onclick="CopyToClipboard('tag26956');return false;" class="tag-decoration">release-0.25.350</div><div id="tag10269" onclick="CopyToClipboard('tag10269');return false;" class="tag-decoration">release-v0</div><div id="tag17441" onclick="CopyToClipboard('tag17441');return false;" class="tag-decoration">release-v0.25</div><div id="tag24219" onclick="CopyToClipboard('tag24219');return false;" class="tag-decoration">release-v0.25.350</div></td><td>Releases</td><td><a href="https://github.com/hotio/jackett/commit/2468e4728cee80ef8bf6f2be0999633477e08231" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/52514791808" target="_blank">2026-12-29 11:52:43</a></td></tr>
<tr><td><div id="tag9956" onclick="CopyToClipboard('tag9956');return false;" class="tag-decoration">testing</div><div id="tag24268" onclick="CopyToClipboard('tag24268');return false;" class="tag-decoration">testing-7dd6ce8</div><div id="tag764" onclick="CopyToClipboard('tag764');return false;" class="tag-decoration">testing-0.25.350</div><div id="tag15871" onclick="CopyToClipboard('tag15871');return false;" class="tag-decoration">testing-v0</div><div id="tag20858" onclick="CopyToClipboard('tag20858');return false;" class="tag-decoration">testing-v0.25</div><div id="tag8286" onclick="CopyToClipboard('tag8286');return false;" class="tag-decoration">testing-v0.25.350</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/jackett/commit/7dd6ce84874c0fbb16f565e7d0c6d15ab96355d4" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/52514830104" target="_blank">2026-12-29 11:52:58</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="jackett" \
        -p 9117:9117 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="9117/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        ghcr.io/hotio/jackett
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      jackett:
        container_name: jackett
        image: ghcr.io/hotio/jackett
        ports:
          - "9117:9117"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=9117/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
