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
<tr><td><div id="tag19316" onclick="CopyToClipboard('tag19316');return false;" class="tag-decoration">nightly</div><div id="tag11444" onclick="CopyToClipboard('tag11444');return false;" class="tag-decoration">nightly-965cd98</div><div id="tag25531" onclick="CopyToClipboard('tag25531');return false;" class="tag-decoration">nightly-3.1.0.5829</div></td><td>nightly</td><td><a href="https://github.com/hotio/prowlarr/commit/965cd9825c81a400d3f4ab63c6ff1d4bb56644f2" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/47568764971" target="_blank">2026-12-05 21:01:22</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag29318" onclick="CopyToClipboard('tag29318');return false;" class="tag-decoration">release</div><div id="tag12457" onclick="CopyToClipboard('tag12457');return false;" class="tag-decoration">release-6903c8d</div><div id="tag21547" onclick="CopyToClipboard('tag21547');return false;" class="tag-decoration">release-3.1.0.5799</div></td><td>master</td><td><a href="https://github.com/hotio/prowlarr/commit/6903c8de0163e6535395e727de424022ea233186" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/47568770872" target="_blank">2026-12-05 21:01:25</a></td></tr>
<tr><td><div id="tag5510" onclick="CopyToClipboard('tag5510');return false;" class="tag-decoration">testing</div><div id="tag345" onclick="CopyToClipboard('tag345');return false;" class="tag-decoration">testing-88686a7</div><div id="tag9789" onclick="CopyToClipboard('tag9789');return false;" class="tag-decoration">testing-3.1.0.5799</div></td><td>develop</td><td><a href="https://github.com/hotio/prowlarr/commit/88686a734d40d2d63c9aeabbf783e5798ed3c4a9" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/47568774251" target="_blank">2026-12-05 21:01:27</a></td></tr>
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
