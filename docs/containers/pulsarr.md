---
hide:
  - toc
title: hotio/pulsarr
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/pulsarr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/pulsarr){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/jamcalli/pulsarr){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag16247" onclick="CopyToClipboard('tag16247');return false;" class="tag-decoration">nightly</div><div id="tag19629" onclick="CopyToClipboard('tag19629');return false;" class="tag-decoration">nightly-5973c8d</div><div id="tag13492" onclick="CopyToClipboard('tag13492');return false;" class="tag-decoration">nightly-1.6.4-beta.16</div><div id="tag28131" onclick="CopyToClipboard('tag28131');return false;" class="tag-decoration">nightly-v1</div><div id="tag12131" onclick="CopyToClipboard('tag12131');return false;" class="tag-decoration">nightly-v1.6</div><div id="tag19735" onclick="CopyToClipboard('tag19735');return false;" class="tag-decoration">nightly-v1.6.4</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/pulsarr/commit/5973c8d8369b635cfac5175885f93bdaac06b5d1" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/pulsarr/actions/runs/52947181525" target="_blank">2026-12-31 10:21:32</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag18080" onclick="CopyToClipboard('tag18080');return false;" class="tag-decoration">release</div><div id="tag8835" onclick="CopyToClipboard('tag8835');return false;" class="tag-decoration">release-4bcceec</div><div id="tag13501" onclick="CopyToClipboard('tag13501');return false;" class="tag-decoration">release-1.6.3</div><div id="tag1944" onclick="CopyToClipboard('tag1944');return false;" class="tag-decoration">release-v1</div><div id="tag29143" onclick="CopyToClipboard('tag29143');return false;" class="tag-decoration">release-v1.6</div><div id="tag7976" onclick="CopyToClipboard('tag7976');return false;" class="tag-decoration">release-v1.6.3</div></td><td>Releases</td><td><a href="https://github.com/hotio/pulsarr/commit/4bcceec2e5af1c37d4281f7fbe213b6d99348ed9" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/pulsarr/actions/runs/52847574521" target="_blank">2026-12-30 21:53:17</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="pulsarr" \
        -p 3003:3003 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="3003/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/pulsarr
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      pulsarr:
        container_name: pulsarr
        image: ghcr.io/hotio/pulsarr
        ports:
          - "3003:3003"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=3003/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
