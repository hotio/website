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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag2802" onclick="CopyToClipboard('tag2802');return false;" class="tag-decoration">release</div><div id="tag16892" onclick="CopyToClipboard('tag16892');return false;" class="tag-decoration">release-2e2a752</div><div id="tag31814" onclick="CopyToClipboard('tag31814');return false;" class="tag-decoration">release-0.25.225</div><div id="tag13220" onclick="CopyToClipboard('tag13220');return false;" class="tag-decoration">release-v0</div><div id="tag16908" onclick="CopyToClipboard('tag16908');return false;" class="tag-decoration">release-v0.25</div><div id="tag27444" onclick="CopyToClipboard('tag27444');return false;" class="tag-decoration">release-v0.25.225</div></td><td>Releases</td><td><a href="https://github.com/hotio/jackett/commit/2e2a752e0293b6ce08e13b22b6dedd1aa10cf244" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/50596300840" target="_blank">2026-12-20 07:25:25</a></td></tr>
<tr><td><div id="tag25659" onclick="CopyToClipboard('tag25659');return false;" class="tag-decoration">testing</div><div id="tag30448" onclick="CopyToClipboard('tag30448');return false;" class="tag-decoration">testing-7686c11</div><div id="tag4582" onclick="CopyToClipboard('tag4582');return false;" class="tag-decoration">testing-0.25.232</div><div id="tag30636" onclick="CopyToClipboard('tag30636');return false;" class="tag-decoration">testing-v0</div><div id="tag2705" onclick="CopyToClipboard('tag2705');return false;" class="tag-decoration">testing-v0.25</div><div id="tag20249" onclick="CopyToClipboard('tag20249');return false;" class="tag-decoration">testing-v0.25.232</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/jackett/commit/7686c11b7d35f43e9e17d1c57dca3f28a7791100" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/50757455126" target="_blank">2026-12-21 08:09:51</a></td></tr>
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
