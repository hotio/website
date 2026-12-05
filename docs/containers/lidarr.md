---
hide:
  - toc
title: hotio/lidarr
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/lidarr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/lidarr){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/lidarr/lidarr){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag14894" onclick="CopyToClipboard('tag14894');return false;" class="tag-decoration">nightly</div><div id="tag6306" onclick="CopyToClipboard('tag6306');return false;" class="tag-decoration">nightly-6018b89</div><div id="tag9420" onclick="CopyToClipboard('tag9420');return false;" class="tag-decoration">nightly-4.0.0.5260</div></td><td>nightly</td><td><a href="https://github.com/hotio/lidarr/commit/6018b890ca42a9156db52942ec48df854840a3cd" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/lidarr/actions/runs/47580477587" target="_blank">2026-12-05 23:05:11</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag14332" onclick="CopyToClipboard('tag14332');return false;" class="tag-decoration">release</div><div id="tag13934" onclick="CopyToClipboard('tag13934');return false;" class="tag-decoration">release-8d24a23</div><div id="tag9306" onclick="CopyToClipboard('tag9306');return false;" class="tag-decoration">release-3.1.6.5079</div></td><td>master</td><td><a href="https://github.com/hotio/lidarr/commit/8d24a23d88177c1670f391c81bd4ee9afd91da32" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/lidarr/actions/runs/47580477005" target="_blank">2026-12-05 23:05:10</a></td></tr>
<tr><td><div id="tag15400" onclick="CopyToClipboard('tag15400');return false;" class="tag-decoration">testing</div><div id="tag17653" onclick="CopyToClipboard('tag17653');return false;" class="tag-decoration">testing-c8d5911</div><div id="tag12014" onclick="CopyToClipboard('tag12014');return false;" class="tag-decoration">testing-3.2.1.5196</div></td><td>develop</td><td><a href="https://github.com/hotio/lidarr/commit/c8d591143fe1e6969a15493d60d1f0aa5af15d2e" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/lidarr/actions/runs/47580476021" target="_blank">2026-12-05 23:05:10</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="lidarr" \
        -p 8686:8686 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="8686/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/lidarr
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      lidarr:
        container_name: lidarr
        image: ghcr.io/hotio/lidarr
        ports:
          - "8686:8686"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=8686/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
