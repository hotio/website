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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag1487" onclick="CopyToClipboard('tag1487');return false;" class="tag-decoration">release</div><div id="tag16616" onclick="CopyToClipboard('tag16616');return false;" class="tag-decoration">release-b831023</div><div id="tag12630" onclick="CopyToClipboard('tag12630');return false;" class="tag-decoration">release-0.25.118</div><div id="tag26685" onclick="CopyToClipboard('tag26685');return false;" class="tag-decoration">release-v0</div><div id="tag15507" onclick="CopyToClipboard('tag15507');return false;" class="tag-decoration">release-v0.25</div><div id="tag1132" onclick="CopyToClipboard('tag1132');return false;" class="tag-decoration">release-v0.25.118</div></td><td>Releases</td><td><a href="https://github.com/hotio/jackett/commit/b831023c8576969506dc7a573079856bf1e153b3" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/48318280452" target="_blank">2026-12-09 13:58:20</a></td></tr>
<tr><td><div id="tag29727" onclick="CopyToClipboard('tag29727');return false;" class="tag-decoration">testing</div><div id="tag16202" onclick="CopyToClipboard('tag16202');return false;" class="tag-decoration">testing-eaf9ab1</div><div id="tag5825" onclick="CopyToClipboard('tag5825');return false;" class="tag-decoration">testing-0.25.112</div><div id="tag18734" onclick="CopyToClipboard('tag18734');return false;" class="tag-decoration">testing-v0</div><div id="tag30889" onclick="CopyToClipboard('tag30889');return false;" class="tag-decoration">testing-v0.25</div><div id="tag1730" onclick="CopyToClipboard('tag1730');return false;" class="tag-decoration">testing-v0.25.112</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/jackett/commit/eaf9ab1930201bdf5ffb85b8275522a3b6800b22" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/48088588921" target="_blank">2026-12-08 15:02:15</a></td></tr>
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
