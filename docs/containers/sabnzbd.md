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
<tr><td><div id="tag13257" onclick="CopyToClipboard('tag13257');return false;" class="tag-decoration">nightly</div><div id="tag14906" onclick="CopyToClipboard('tag14906');return false;" class="tag-decoration">nightly-b37b6b0</div><div id="tag14043" onclick="CopyToClipboard('tag14043');return false;" class="tag-decoration">nightly-38177eca21a0a202b33d12720e36750d505625c4</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/sabnzbd/commit/b37b6b0407c4ff4a6dd2206ad2ab07e96b86d18c" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/46406036433" target="_blank">2026-11-30 11:05:29</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag8599" onclick="CopyToClipboard('tag8599');return false;" class="tag-decoration">release</div><div id="tag23592" onclick="CopyToClipboard('tag23592');return false;" class="tag-decoration">release-45df678</div><div id="tag17810" onclick="CopyToClipboard('tag17810');return false;" class="tag-decoration">release-5.1.3</div><div id="tag12463" onclick="CopyToClipboard('tag12463');return false;" class="tag-decoration">release-v5</div><div id="tag1256" onclick="CopyToClipboard('tag1256');return false;" class="tag-decoration">release-v5.1</div><div id="tag8498" onclick="CopyToClipboard('tag8498');return false;" class="tag-decoration">release-v5.1.3</div></td><td>Releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/45df67830a8a3e2d157796d85b7f07b44771ded8" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/46107911678" target="_blank">2026-11-28 04:31:02</a></td></tr>
<tr><td><div id="tag15971" onclick="CopyToClipboard('tag15971');return false;" class="tag-decoration">testing</div><div id="tag9105" onclick="CopyToClipboard('tag9105');return false;" class="tag-decoration">testing-059e95f</div><div id="tag14415" onclick="CopyToClipboard('tag14415');return false;" class="tag-decoration">testing-5.2.0RC3</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/059e95fad6c38bafc47ae247d2fe3db25ac3beeb" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/46107913144" target="_blank">2026-11-28 04:31:04</a></td></tr>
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
