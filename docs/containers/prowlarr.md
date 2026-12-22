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
<tr><td><div id="tag16607" onclick="CopyToClipboard('tag16607');return false;" class="tag-decoration">nightly</div><div id="tag26681" onclick="CopyToClipboard('tag26681');return false;" class="tag-decoration">nightly-f5cad37</div><div id="tag31990" onclick="CopyToClipboard('tag31990');return false;" class="tag-decoration">nightly-3.3.0.5874</div></td><td>nightly</td><td><a href="https://github.com/hotio/prowlarr/commit/f5cad3748619a421205aa397ee555614c8d889db" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/50685702775" target="_blank">2026-12-20 22:00:55</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag16747" onclick="CopyToClipboard('tag16747');return false;" class="tag-decoration">release</div><div id="tag2058" onclick="CopyToClipboard('tag2058');return false;" class="tag-decoration">release-b7c5a05</div><div id="tag29482" onclick="CopyToClipboard('tag29482');return false;" class="tag-decoration">release-3.1.0.5799</div></td><td>master</td><td><a href="https://github.com/hotio/prowlarr/commit/b7c5a05308c0d5784fbef960ef2b7a4afdfa0051" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/50386253063" target="_blank">2026-12-18 20:53:42</a></td></tr>
<tr><td><div id="tag5051" onclick="CopyToClipboard('tag5051');return false;" class="tag-decoration">testing</div><div id="tag14242" onclick="CopyToClipboard('tag14242');return false;" class="tag-decoration">testing-f2b84cf</div><div id="tag13696" onclick="CopyToClipboard('tag13696');return false;" class="tag-decoration">testing-3.2.0.5840</div></td><td>develop</td><td><a href="https://github.com/hotio/prowlarr/commit/f2b84cfb48e4517054b4cc21df601ff876d482e6" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/50941302808" target="_blank">2026-12-22 01:05:34</a></td></tr>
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
