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
<tr><td><div id="tag1374" onclick="CopyToClipboard('tag1374');return false;" class="tag-decoration">nightly</div><div id="tag29720" onclick="CopyToClipboard('tag29720');return false;" class="tag-decoration">nightly-4cc3aad</div><div id="tag26952" onclick="CopyToClipboard('tag26952');return false;" class="tag-decoration">nightly-9528f5a4f48fe454eda502b6a138863559fe3ee5</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/sabnzbd/commit/4cc3aadc47827ad08ee37564efa3304e5ba88830" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/49710319642" target="_blank">2026-12-16 03:28:42</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag17634" onclick="CopyToClipboard('tag17634');return false;" class="tag-decoration">release</div><div id="tag14786" onclick="CopyToClipboard('tag14786');return false;" class="tag-decoration">release-20aa7e3</div><div id="tag11218" onclick="CopyToClipboard('tag11218');return false;" class="tag-decoration">release-5.2.0</div><div id="tag3892" onclick="CopyToClipboard('tag3892');return false;" class="tag-decoration">release-v5</div><div id="tag27166" onclick="CopyToClipboard('tag27166');return false;" class="tag-decoration">release-v5.2</div><div id="tag30649" onclick="CopyToClipboard('tag30649');return false;" class="tag-decoration">release-v5.2.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/20aa7e303da2b918f54a0327856de90e221101cd" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/49487093942" target="_blank">2026-12-15 07:20:24</a></td></tr>
<tr><td><div id="tag18633" onclick="CopyToClipboard('tag18633');return false;" class="tag-decoration">testing</div><div id="tag20658" onclick="CopyToClipboard('tag20658');return false;" class="tag-decoration">testing-815a851</div><div id="tag17852" onclick="CopyToClipboard('tag17852');return false;" class="tag-decoration">testing-5.2.0</div><div id="tag9944" onclick="CopyToClipboard('tag9944');return false;" class="tag-decoration">testing-v5</div><div id="tag650" onclick="CopyToClipboard('tag650');return false;" class="tag-decoration">testing-v5.2</div><div id="tag28025" onclick="CopyToClipboard('tag28025');return false;" class="tag-decoration">testing-v5.2.0</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/815a851b3f524470473d0351125a5cceb7d2705f" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/49487092765" target="_blank">2026-12-15 07:20:23</a></td></tr>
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
