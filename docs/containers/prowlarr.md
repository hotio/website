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
<tr><td><div id="tag24539" onclick="CopyToClipboard('tag24539');return false;" class="tag-decoration">nightly</div><div id="tag21389" onclick="CopyToClipboard('tag21389');return false;" class="tag-decoration">nightly-6f41e8d</div><div id="tag27465" onclick="CopyToClipboard('tag27465');return false;" class="tag-decoration">nightly-3.3.0.5913</div></td><td>nightly</td><td><a href="https://github.com/hotio/prowlarr/commit/6f41e8d8b12cab1ea9a39db13c9a90d45a6127ce" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/52878566749" target="_blank">2026-12-31 01:26:15</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag1337" onclick="CopyToClipboard('tag1337');return false;" class="tag-decoration">release</div><div id="tag30662" onclick="CopyToClipboard('tag30662');return false;" class="tag-decoration">release-9688f59</div><div id="tag32037" onclick="CopyToClipboard('tag32037');return false;" class="tag-decoration">release-3.2.1.5871</div></td><td>master</td><td><a href="https://github.com/hotio/prowlarr/commit/9688f596d361cb41d229a3ef4b401fb2b5f48df0" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/52833969600" target="_blank">2026-12-30 20:29:50</a></td></tr>
<tr><td><div id="tag5346" onclick="CopyToClipboard('tag5346');return false;" class="tag-decoration">testing</div><div id="tag14110" onclick="CopyToClipboard('tag14110');return false;" class="tag-decoration">testing-4683e4b</div><div id="tag11994" onclick="CopyToClipboard('tag11994');return false;" class="tag-decoration">testing-3.2.1.5871</div></td><td>develop</td><td><a href="https://github.com/hotio/prowlarr/commit/4683e4be9510c5ca2e8ec4e32d195a41c5bf93f7" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/52833935512" target="_blank">2026-12-30 20:29:37</a></td></tr>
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
