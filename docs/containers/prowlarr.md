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
<tr><td><div id="tag18835" onclick="CopyToClipboard('tag18835');return false;" class="tag-decoration">nightly</div><div id="tag9917" onclick="CopyToClipboard('tag9917');return false;" class="tag-decoration">nightly-9f4c182</div><div id="tag29545" onclick="CopyToClipboard('tag29545');return false;" class="tag-decoration">nightly-3.3.0.5906</div></td><td>nightly</td><td><a href="https://github.com/hotio/prowlarr/commit/9f4c182c7bdb5826351dd050c2b2e159d799d49c" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/52641743096" target="_blank">2026-12-30 00:00:23</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag31637" onclick="CopyToClipboard('tag31637');return false;" class="tag-decoration">release</div><div id="tag18425" onclick="CopyToClipboard('tag18425');return false;" class="tag-decoration">release-e8d6115</div><div id="tag8518" onclick="CopyToClipboard('tag8518');return false;" class="tag-decoration">release-3.2.1.5871</div></td><td>master</td><td><a href="https://github.com/hotio/prowlarr/commit/e8d6115e56f1ed91855e4c568513e0935dc203bf" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/52687559149" target="_blank">2026-12-30 05:32:52</a></td></tr>
<tr><td><div id="tag8427" onclick="CopyToClipboard('tag8427');return false;" class="tag-decoration">testing</div><div id="tag26679" onclick="CopyToClipboard('tag26679');return false;" class="tag-decoration">testing-d95aedc</div><div id="tag6742" onclick="CopyToClipboard('tag6742');return false;" class="tag-decoration">testing-3.2.1.5871</div></td><td>develop</td><td><a href="https://github.com/hotio/prowlarr/commit/d95aedcc891674c699f5a2b222cb040664f0dfd0" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/51911588498" target="_blank">2026-12-26 06:50:21</a></td></tr>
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
