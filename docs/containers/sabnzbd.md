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
<tr><td><div id="tag1007" onclick="CopyToClipboard('tag1007');return false;" class="tag-decoration">nightly</div><div id="tag14382" onclick="CopyToClipboard('tag14382');return false;" class="tag-decoration">nightly-d5cdda0</div><div id="tag17297" onclick="CopyToClipboard('tag17297');return false;" class="tag-decoration">nightly-2dda9c00f5ec1fb084506f1fee077385d620b4ed</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/sabnzbd/commit/d5cdda0645e8f8da9f0b00c8da74bcd7660229bf" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/48034082534" target="_blank">2026-12-08 09:53:46</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag28260" onclick="CopyToClipboard('tag28260');return false;" class="tag-decoration">release</div><div id="tag24622" onclick="CopyToClipboard('tag24622');return false;" class="tag-decoration">release-db3b1f9</div><div id="tag25324" onclick="CopyToClipboard('tag25324');return false;" class="tag-decoration">release-5.1.3</div><div id="tag24000" onclick="CopyToClipboard('tag24000');return false;" class="tag-decoration">release-v5</div><div id="tag18944" onclick="CopyToClipboard('tag18944');return false;" class="tag-decoration">release-v5.1</div><div id="tag16166" onclick="CopyToClipboard('tag16166');return false;" class="tag-decoration">release-v5.1.3</div></td><td>Releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/db3b1f9756ba22f2283942e5d193963c1a61781b" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/47557513205" target="_blank">2026-12-05 19:05:10</a></td></tr>
<tr><td><div id="tag29482" onclick="CopyToClipboard('tag29482');return false;" class="tag-decoration">testing</div><div id="tag23422" onclick="CopyToClipboard('tag23422');return false;" class="tag-decoration">testing-110f3ca</div><div id="tag17063" onclick="CopyToClipboard('tag17063');return false;" class="tag-decoration">testing-5.2.0RC3</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/110f3ca6954129979d72f19957d541a9b26168a7" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/47557518699" target="_blank">2026-12-05 19:05:13</a></td></tr>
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
