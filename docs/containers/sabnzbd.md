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
<tr><td><div id="tag13380" onclick="CopyToClipboard('tag13380');return false;" class="tag-decoration">nightly</div><div id="tag4027" onclick="CopyToClipboard('tag4027');return false;" class="tag-decoration">nightly-5c4a913</div><div id="tag2963" onclick="CopyToClipboard('tag2963');return false;" class="tag-decoration">nightly-cd712d95a60f8466a1b848df9b37e6bd64568cbb</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/sabnzbd/commit/5c4a913c84cc65074bb841b7c13875dfe3d6f23b" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/52846792965" target="_blank">2026-12-30 21:48:12</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag10493" onclick="CopyToClipboard('tag10493');return false;" class="tag-decoration">release</div><div id="tag4043" onclick="CopyToClipboard('tag4043');return false;" class="tag-decoration">release-73abc74</div><div id="tag11379" onclick="CopyToClipboard('tag11379');return false;" class="tag-decoration">release-5.2.1</div><div id="tag4001" onclick="CopyToClipboard('tag4001');return false;" class="tag-decoration">release-v5</div><div id="tag32525" onclick="CopyToClipboard('tag32525');return false;" class="tag-decoration">release-v5.2</div><div id="tag19516" onclick="CopyToClipboard('tag19516');return false;" class="tag-decoration">release-v5.2.1</div></td><td>Releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/73abc749cfae861d175ab838305eeb6cbd0fb184" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/52846785384" target="_blank">2026-12-30 21:48:09</a></td></tr>
<tr><td><div id="tag2505" onclick="CopyToClipboard('tag2505');return false;" class="tag-decoration">testing</div><div id="tag16377" onclick="CopyToClipboard('tag16377');return false;" class="tag-decoration">testing-61e4124</div><div id="tag9924" onclick="CopyToClipboard('tag9924');return false;" class="tag-decoration">testing-5.2.1</div><div id="tag16596" onclick="CopyToClipboard('tag16596');return false;" class="tag-decoration">testing-v5</div><div id="tag16815" onclick="CopyToClipboard('tag16815');return false;" class="tag-decoration">testing-v5.2</div><div id="tag22747" onclick="CopyToClipboard('tag22747');return false;" class="tag-decoration">testing-v5.2.1</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/61e412459a49ccdcecaec31296304c6914526dc2" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/52846792940" target="_blank">2026-12-30 21:48:12</a></td></tr>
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
