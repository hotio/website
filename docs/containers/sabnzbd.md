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
<tr><td><div id="tag20232" onclick="CopyToClipboard('tag20232');return false;" class="tag-decoration">nightly</div><div id="tag11530" onclick="CopyToClipboard('tag11530');return false;" class="tag-decoration">nightly-8b60ea2</div><div id="tag9755" onclick="CopyToClipboard('tag9755');return false;" class="tag-decoration">nightly-b3b65b9ffd3314739906a75f4cb7c3b5a70a1e4a</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/sabnzbd/commit/8b60ea2e3017597c311b68ca713c334586b9becb" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/53236057409" target="_blank">2027-01-02 02:29:58</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag20482" onclick="CopyToClipboard('tag20482');return false;" class="tag-decoration">release</div><div id="tag31011" onclick="CopyToClipboard('tag31011');return false;" class="tag-decoration">release-2574dbd</div><div id="tag16860" onclick="CopyToClipboard('tag16860');return false;" class="tag-decoration">release-5.2.1</div><div id="tag1273" onclick="CopyToClipboard('tag1273');return false;" class="tag-decoration">release-v5</div><div id="tag3970" onclick="CopyToClipboard('tag3970');return false;" class="tag-decoration">release-v5.2</div><div id="tag29189" onclick="CopyToClipboard('tag29189');return false;" class="tag-decoration">release-v5.2.1</div></td><td>Releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/2574dbdbfa8e1b7bf4177cf59aae27305c44d4a0" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/53100727741" target="_blank">2027-01-01 06:29:00</a></td></tr>
<tr><td><div id="tag31475" onclick="CopyToClipboard('tag31475');return false;" class="tag-decoration">testing</div><div id="tag22447" onclick="CopyToClipboard('tag22447');return false;" class="tag-decoration">testing-1178f2c</div><div id="tag25262" onclick="CopyToClipboard('tag25262');return false;" class="tag-decoration">testing-5.2.1</div><div id="tag24358" onclick="CopyToClipboard('tag24358');return false;" class="tag-decoration">testing-v5</div><div id="tag8047" onclick="CopyToClipboard('tag8047');return false;" class="tag-decoration">testing-v5.2</div><div id="tag25363" onclick="CopyToClipboard('tag25363');return false;" class="tag-decoration">testing-v5.2.1</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/1178f2cdf7cd4d61a768c8850beaffd50fbc2c66" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/53100718722" target="_blank">2027-01-01 06:28:55</a></td></tr>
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
