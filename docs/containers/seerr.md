---
hide:
  - toc
title: hotio/seerr
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/seerr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/seerr){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/seerr-team/seerr){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag3305" onclick="CopyToClipboard('tag3305');return false;" class="tag-decoration">nightly</div><div id="tag9840" onclick="CopyToClipboard('tag9840');return false;" class="tag-decoration">nightly-e3dd2d1</div><div id="tag24010" onclick="CopyToClipboard('tag24010');return false;" class="tag-decoration">nightly-324893f75b22a1d5821d4dc8e39b2de3d8bd5771</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/seerr/commit/e3dd2d13080d54691fbb1307d7facd0776776d75" target="_blank">Modified: packages.txt</a></td><td><a href="https://github.com/hotio/seerr/actions/runs/51822406164" target="_blank">2026-12-25 17:32:01</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag30134" onclick="CopyToClipboard('tag30134');return false;" class="tag-decoration">release</div><div id="tag31001" onclick="CopyToClipboard('tag31001');return false;" class="tag-decoration">release-4b72f2e</div><div id="tag9222" onclick="CopyToClipboard('tag9222');return false;" class="tag-decoration">release-3.5.2</div><div id="tag28641" onclick="CopyToClipboard('tag28641');return false;" class="tag-decoration">release-v3</div><div id="tag25869" onclick="CopyToClipboard('tag25869');return false;" class="tag-decoration">release-v3.5</div><div id="tag14873" onclick="CopyToClipboard('tag14873');return false;" class="tag-decoration">release-v3.5.2</div></td><td>Releases</td><td><a href="https://github.com/hotio/seerr/commit/4b72f2e9693af5781302af3d0d85e99fc8aae908" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/seerr/actions/runs/51381123743" target="_blank">2026-12-23 16:24:40</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="seerr" \
        -p 5055:5055 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="5055/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        ghcr.io/hotio/seerr
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      seerr:
        container_name: seerr
        image: ghcr.io/hotio/seerr
        ports:
          - "5055:5055"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=5055/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
