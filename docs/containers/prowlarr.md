---
hide:
  - toc
title: hotio/prowlarr
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/prowlarr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/prowlarr){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/prowlarr/prowlarr){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag7509" onclick="CopyToClipboard('tag7509');return false;" class="tag-decoration">nightly</div><div id="tag26987" onclick="CopyToClipboard('tag26987');return false;" class="tag-decoration">nightly-4d5a6b6</div><div id="tag536" onclick="CopyToClipboard('tag536');return false;" class="tag-decoration">nightly-3.2.1.5868</div></td><td>nightly</td><td><a href="https://github.com/hotio/prowlarr/commit/4d5a6b6a25eb7d08419ea76c5ef9ed76627808c1" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/50225519724" target="_blank">2026-12-18 04:33:12</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag17776" onclick="CopyToClipboard('tag17776');return false;" class="tag-decoration">release</div><div id="tag1553" onclick="CopyToClipboard('tag1553');return false;" class="tag-decoration">release-2320af8</div><div id="tag1669" onclick="CopyToClipboard('tag1669');return false;" class="tag-decoration">release-3.1.0.5799</div></td><td>master</td><td><a href="https://github.com/hotio/prowlarr/commit/2320af8ad244fe8cfcdd6a1d608de3c7a13d1e07" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/49955244395" target="_blank">2026-12-17 01:58:22</a></td></tr>
<tr><td><div id="tag3659" onclick="CopyToClipboard('tag3659');return false;" class="tag-decoration">testing</div><div id="tag11911" onclick="CopyToClipboard('tag11911');return false;" class="tag-decoration">testing-fd8ecd8</div><div id="tag21384" onclick="CopyToClipboard('tag21384');return false;" class="tag-decoration">testing-3.2.0.5840</div></td><td>develop</td><td><a href="https://github.com/hotio/prowlarr/commit/fd8ecd8405e2ca6039619f14eccd111262b4798d" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/50225530452" target="_blank">2026-12-18 04:33:17</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="prowlarr" \
        -p 9696:9696 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="9696/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        ghcr.io/hotio/prowlarr
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      prowlarr:
        container_name: prowlarr
        image: ghcr.io/hotio/prowlarr
        ports:
          - "9696:9696"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=9696/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
