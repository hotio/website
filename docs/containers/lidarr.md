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
<tr><td><div id="tag23970" onclick="CopyToClipboard('tag23970');return false;" class="tag-decoration">nightly</div><div id="tag9540" onclick="CopyToClipboard('tag9540');return false;" class="tag-decoration">nightly-8ee7cd0</div><div id="tag5623" onclick="CopyToClipboard('tag5623');return false;" class="tag-decoration">nightly-4.0.0.5294</div></td><td>nightly</td><td><a href="https://github.com/hotio/lidarr/commit/8ee7cd0135c06bf3732523d24cdfc04576b3d60f" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/lidarr/actions/runs/48871055689" target="_blank">2026-12-11 20:39:09</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag17228" onclick="CopyToClipboard('tag17228');return false;" class="tag-decoration">release</div><div id="tag28371" onclick="CopyToClipboard('tag28371');return false;" class="tag-decoration">release-1c38948</div><div id="tag19055" onclick="CopyToClipboard('tag19055');return false;" class="tag-decoration">release-3.1.6.5079</div></td><td>master</td><td><a href="https://github.com/hotio/lidarr/commit/1c389482d5eebd61a89ebc33e8451bbefba756b8" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/lidarr/actions/runs/49466209697" target="_blank">2026-12-15 04:50:30</a></td></tr>
<tr><td><div id="tag22737" onclick="CopyToClipboard('tag22737');return false;" class="tag-decoration">testing</div><div id="tag15674" onclick="CopyToClipboard('tag15674');return false;" class="tag-decoration">testing-321e8d1</div><div id="tag24188" onclick="CopyToClipboard('tag24188');return false;" class="tag-decoration">testing-4.0.0.5292</div></td><td>develop</td><td><a href="https://github.com/hotio/lidarr/commit/321e8d1f93622f4f557cb2e75450272aed65f330" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/lidarr/actions/runs/49466200711" target="_blank">2026-12-15 04:50:26</a></td></tr>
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
