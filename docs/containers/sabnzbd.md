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
<tr><td><div id="tag10251" onclick="CopyToClipboard('tag10251');return false;" class="tag-decoration">nightly</div><div id="tag11825" onclick="CopyToClipboard('tag11825');return false;" class="tag-decoration">nightly-d989057</div><div id="tag25899" onclick="CopyToClipboard('tag25899');return false;" class="tag-decoration">nightly-c0eb3ad55f193377e530fb12a4064e64fdc967a2</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/sabnzbd/commit/d989057acaa35082044f95f698fde1f1673248a1" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/51123422935" target="_blank">2026-12-22 17:29:23</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag20512" onclick="CopyToClipboard('tag20512');return false;" class="tag-decoration">release</div><div id="tag4606" onclick="CopyToClipboard('tag4606');return false;" class="tag-decoration">release-694dd11</div><div id="tag25028" onclick="CopyToClipboard('tag25028');return false;" class="tag-decoration">release-5.2.0</div><div id="tag10426" onclick="CopyToClipboard('tag10426');return false;" class="tag-decoration">release-v5</div><div id="tag9941" onclick="CopyToClipboard('tag9941');return false;" class="tag-decoration">release-v5.2</div><div id="tag18270" onclick="CopyToClipboard('tag18270');return false;" class="tag-decoration">release-v5.2.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/694dd111b2ab8447e8e0dce19ba2f31f7f7be92e" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/50959080671" target="_blank">2026-12-22 03:00:15</a></td></tr>
<tr><td><div id="tag30972" onclick="CopyToClipboard('tag30972');return false;" class="tag-decoration">testing</div><div id="tag25133" onclick="CopyToClipboard('tag25133');return false;" class="tag-decoration">testing-28417cd</div><div id="tag3455" onclick="CopyToClipboard('tag3455');return false;" class="tag-decoration">testing-5.2.1RC1</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/28417cd02738a504f8b8180d99b9a7527e323abc" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/50959083258" target="_blank">2026-12-22 03:00:16</a></td></tr>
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
