---
hide:
  - toc
title: hotio/sabnzbd
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/sabnzbd){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/sabnzbd){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/sabnzbd/sabnzbd){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag20205" onclick="CopyToClipboard('tag20205');return false;" class="tag-decoration">nightly</div><div id="tag12675" onclick="CopyToClipboard('tag12675');return false;" class="tag-decoration">nightly-fbd08b7</div><div id="tag1118" onclick="CopyToClipboard('tag1118');return false;" class="tag-decoration">nightly-79a08d6c10ba62bc39be17ddd993ed72ba1255d7</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/sabnzbd/commit/fbd08b7488d9d47d4d89220ed6ddd59e66be61f5" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/50199181255" target="_blank">2026-12-18 01:12:39</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag18677" onclick="CopyToClipboard('tag18677');return false;" class="tag-decoration">release</div><div id="tag280" onclick="CopyToClipboard('tag280');return false;" class="tag-decoration">release-61cdd38</div><div id="tag31284" onclick="CopyToClipboard('tag31284');return false;" class="tag-decoration">release-5.2.0</div><div id="tag1153" onclick="CopyToClipboard('tag1153');return false;" class="tag-decoration">release-v5</div><div id="tag7793" onclick="CopyToClipboard('tag7793');return false;" class="tag-decoration">release-v5.2</div><div id="tag13741" onclick="CopyToClipboard('tag13741');return false;" class="tag-decoration">release-v5.2.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/61cdd38978e22d9c9cf8a3eb0f0c291a6317967a" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/50199189183" target="_blank">2026-12-18 01:12:42</a></td></tr>
<tr><td><div id="tag27478" onclick="CopyToClipboard('tag27478');return false;" class="tag-decoration">testing</div><div id="tag14313" onclick="CopyToClipboard('tag14313');return false;" class="tag-decoration">testing-8a77c95</div><div id="tag12148" onclick="CopyToClipboard('tag12148');return false;" class="tag-decoration">testing-5.2.0</div><div id="tag9345" onclick="CopyToClipboard('tag9345');return false;" class="tag-decoration">testing-v5</div><div id="tag20072" onclick="CopyToClipboard('tag20072');return false;" class="tag-decoration">testing-v5.2</div><div id="tag1593" onclick="CopyToClipboard('tag1593');return false;" class="tag-decoration">testing-v5.2.0</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/8a77c956b6f00a86236198656ff6d762a5506088" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/50371866710" target="_blank">2026-12-18 19:29:32</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="sabnzbd" \
        -p 8080:8080 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e WEBUI_PORTS="8080/tcp" \ #(3)!
        -e ARGS="" \
        -e TZ="Etc/UTC" \
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/sabnzbd
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      sabnzbd:
        container_name: sabnzbd
        image: ghcr.io/hotio/sabnzbd
        ports:
          - "8080:8080"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=8080/tcp #(3)!
          - ARGS
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
