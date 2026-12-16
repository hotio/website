---
hide:
  - toc
title: hotio/radarr
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/radarr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/radarr){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/radarr/radarr){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag9114" onclick="CopyToClipboard('tag9114');return false;" class="tag-decoration">nightly</div><div id="tag3307" onclick="CopyToClipboard('tag3307');return false;" class="tag-decoration">nightly-bdd7c45</div><div id="tag20111" onclick="CopyToClipboard('tag20111');return false;" class="tag-decoration">nightly-7.1.2.11085</div></td><td>nightly</td><td><a href="https://github.com/hotio/radarr/commit/bdd7c452d33d3c65efa8382b2de5848f45e1f515" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/49925460060" target="_blank">2026-12-16 22:52:28</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag10985" onclick="CopyToClipboard('tag10985');return false;" class="tag-decoration">release</div><div id="tag19409" onclick="CopyToClipboard('tag19409');return false;" class="tag-decoration">release-ffbd250</div><div id="tag32614" onclick="CopyToClipboard('tag32614');return false;" class="tag-decoration">release-7.0.3.10918</div></td><td>master</td><td><a href="https://github.com/hotio/radarr/commit/ffbd2507cdea4c7ed0681d5fa11cfaa47fd67632" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/49925370780" target="_blank">2026-12-16 22:51:59</a></td></tr>
<tr><td><div id="tag21778" onclick="CopyToClipboard('tag21778');return false;" class="tag-decoration">testing</div><div id="tag7824" onclick="CopyToClipboard('tag7824');return false;" class="tag-decoration">testing-217f6bf</div><div id="tag8528" onclick="CopyToClipboard('tag8528');return false;" class="tag-decoration">testing-7.1.1.11035</div></td><td>develop</td><td><a href="https://github.com/hotio/radarr/commit/217f6bfe04b3ccdd2c0ecba9eba2d9319f889661" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/49925378846" target="_blank">2026-12-16 22:52:01</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="radarr" \
        -p 7878:7878 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="7878/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/radarr
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      radarr:
        container_name: radarr
        image: ghcr.io/hotio/radarr
        ports:
          - "7878:7878"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=7878/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
