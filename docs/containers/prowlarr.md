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
<tr><td><div id="tag25014" onclick="CopyToClipboard('tag25014');return false;" class="tag-decoration">nightly</div><div id="tag23188" onclick="CopyToClipboard('tag23188');return false;" class="tag-decoration">nightly-2935a6b</div><div id="tag4797" onclick="CopyToClipboard('tag4797');return false;" class="tag-decoration">nightly-3.3.0.5906</div></td><td>nightly</td><td><a href="https://github.com/hotio/prowlarr/commit/2935a6bb59ad5e2cfe1b699aaf2860443e282d07" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/52833935351" target="_blank">2026-12-30 20:29:36</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag31161" onclick="CopyToClipboard('tag31161');return false;" class="tag-decoration">release</div><div id="tag17867" onclick="CopyToClipboard('tag17867');return false;" class="tag-decoration">release-e8d6115</div><div id="tag3564" onclick="CopyToClipboard('tag3564');return false;" class="tag-decoration">release-3.2.1.5871</div></td><td>master</td><td><a href="https://github.com/hotio/prowlarr/commit/e8d6115e56f1ed91855e4c568513e0935dc203bf" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/52687559149" target="_blank">2026-12-30 05:32:52</a></td></tr>
<tr><td><div id="tag10895" onclick="CopyToClipboard('tag10895');return false;" class="tag-decoration">testing</div><div id="tag20394" onclick="CopyToClipboard('tag20394');return false;" class="tag-decoration">testing-4683e4b</div><div id="tag10683" onclick="CopyToClipboard('tag10683');return false;" class="tag-decoration">testing-3.2.1.5871</div></td><td>develop</td><td><a href="https://github.com/hotio/prowlarr/commit/4683e4be9510c5ca2e8ec4e32d195a41c5bf93f7" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/52833935512" target="_blank">2026-12-30 20:29:37</a></td></tr>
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
