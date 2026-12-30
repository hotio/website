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
<tr><td><div id="tag17236" onclick="CopyToClipboard('tag17236');return false;" class="tag-decoration">nightly</div><div id="tag19415" onclick="CopyToClipboard('tag19415');return false;" class="tag-decoration">nightly-6442abf</div><div id="tag9357" onclick="CopyToClipboard('tag9357');return false;" class="tag-decoration">nightly-3.3.0.5906</div></td><td>nightly</td><td><a href="https://github.com/hotio/prowlarr/commit/6442abfb10c46faf63b82c098b016d88184aeae5" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/52687554369" target="_blank">2026-12-30 05:32:50</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag26164" onclick="CopyToClipboard('tag26164');return false;" class="tag-decoration">release</div><div id="tag6835" onclick="CopyToClipboard('tag6835');return false;" class="tag-decoration">release-e8d6115</div><div id="tag19306" onclick="CopyToClipboard('tag19306');return false;" class="tag-decoration">release-3.2.1.5871</div></td><td>master</td><td><a href="https://github.com/hotio/prowlarr/commit/e8d6115e56f1ed91855e4c568513e0935dc203bf" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/52687559149" target="_blank">2026-12-30 05:32:52</a></td></tr>
<tr><td><div id="tag2271" onclick="CopyToClipboard('tag2271');return false;" class="tag-decoration">testing</div><div id="tag14675" onclick="CopyToClipboard('tag14675');return false;" class="tag-decoration">testing-20a0622</div><div id="tag12159" onclick="CopyToClipboard('tag12159');return false;" class="tag-decoration">testing-3.2.1.5871</div></td><td>develop</td><td><a href="https://github.com/hotio/prowlarr/commit/20a06227fce4a0836323627ec4faa90250025e2e" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/52687551409" target="_blank">2026-12-30 05:32:48</a></td></tr>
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
